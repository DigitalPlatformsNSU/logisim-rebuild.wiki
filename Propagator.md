Тут рассказывается в подробностях о работе объектов класса Propagator + некоторая часть о CircuitState.


***

Распространение сигнала всегда начинается с методов propagate или step. Второй используется при пошаговом распространении сигнала, первый - во всех остальных случаях

Листинг кода с комментариями:
```
public void propagate() {
        oscPoints.clear();
        clearDirtyPoints();
        clearDirtyComponents(); //очищаем (де-факто обрабатываем) набор грязных компонентов и Points

        int oscThreshold = simLimit; // simLimit = 1000. Это лимит шагов распространения сигнала, после которого схема считается возбужденной
        int logThreshold = 3 * oscThreshold / 4; //мягкий лимит, нужен для рисования кружочков при возбуждении
        int iters = 0;
        while (!toProcess.isEmpty()) { //распространяем сигнал, пока есть грязные элементы в toProcess
            iters++;

            if (iters < logThreshold) {
                stepInternal(null); //просто делаем шаг распространения сигнал
            } else if (iters < oscThreshold) {
                oscAdding = true;
                stepInternal(oscPoints); //также распространяем сигнал, но запоминаем, где находится сигнал в данный момент
            } else {
                isOscillating = true; //мы зациклились, распространение сигнала прекращаем
                oscAdding = false;
                return;
            }
        }
        isOscillating = false;
        oscAdding = false;
        oscPoints.clear();
    }
```

в step то же самое, только цикла (так как делается лишь один шаг распространения) и проверки на возбуждение нет

Перед stepInternal взглянем на очередь (с приоритетом) toProcess, вернее на то, что в ней лежит.
А лежат в ней SetData с такими параметрами (комментарии оригинальные):
```
        int time;
        int serialNumber;
        CircuitState state; // state of circuit containing component
        Component cause;    // component emitting the value
        Location loc;       // the location at which value is emitted
        Value val;          // value being emitted
        SetData next = null;
```

Переходим к stepInternal (английские комментарии принадлежат автору Logisim)

```
private void stepInternal(PropagationPoints changedPoints) {
        if (toProcess.isEmpty()) return;

        // update clock
        clock = toProcess.peek().time;

        // propagate all values for this clock tick
        // нужно, чтобы разграничить изначальные грязные вершины и добавленные при этой итерации
        HashMap<CircuitState,HashSet<ComponentPoint>> visited
            = new HashMap<CircuitState,HashSet<ComponentPoint>>();
        while (true) {
            SetData data = toProcess.peek();
            if (data == null || data.time != clock) break; //если очередь пуста или текущая голова очереди добавилась при текущей итерации, то выходим из цикла
            toProcess.remove();
            CircuitState state = data.state;

            // if it's already handled for this clock tick, continue
            HashSet<ComponentPoint> handled = visited.get(state);
            if (handled != null) {
                if (!handled.add(new ComponentPoint(data.cause, data.loc))) continue; //компонент уже обрабатывался, возвращаемся в начала
            } else {
                handled = new HashSet<ComponentPoint>();
                visited.put(state, handled);
                handled.add(new ComponentPoint(data.cause, data.loc)); //добавляем в множество обработанных вершин
            }

            //эта часть кода выполняется, если 750 < iters < 1000, тогда мы начинаем запоминать местоположение сигнала  
            if (changedPoints != null) changedPoints.add(state, data.loc);

            // change the information about value
            SetData oldHead = state.causes.get(data.loc);
            Value   oldVal  = computeValue(oldHead);
            SetData newHead = addCause(state, oldHead, data); 
            Value   newVal  = computeValue(newHead);

            // if the value at point has changed, propagate it
            if (!newVal.equals(oldVal)) {
                state.markPointAsDirty(data.loc);
            }
        }

        clearDirtyPoints();
        clearDirtyComponents();
    }
```
Про обработку dirtyPoints написано в другой вики-страничке.
Взглянем на обработку грязных компонент. 

```
void processDirtyComponents() {
        if (!dirtyComponents.isEmpty()) {
            // This seeming wasted copy is to avoid ConcurrentModifications
            // if we used an iterator instead.
            // Найти вариант, при котором это было б необходимо, я не смог, возможно, это пережитки старых версий Java
            Object[] toProcess;
            RuntimeException firstException = null;
            for (int tries = 4; true; tries--) {
                try {
                    toProcess = dirtyComponents.toArray();
                    break;
                } catch (RuntimeException e) {
                    if (firstException == null) firstException = e;
                    if (tries == 0) {
                        toProcess = new Object[0];
                        dirtyComponents = new SmallSet<Component>();
                        throw firstException;
                    }
                }
            }

            dirtyComponents.clear();
            for (Object compObj : toProcess) {
                if (compObj instanceof Component) {
                    Component comp = (Component) compObj;
                    comp.propagate(this); //переходим к обработке элемента. Подробнее чуть ниже
                    if (comp.getFactory() instanceof Pin && parentState != null) { 
                        // should be propagated in superstate
                        parentComp.propagate(parentState);
                    }
                }
            }
        }

        CircuitState[] subs = new CircuitState[substates.size()];
        for (CircuitState substate : substates.toArray(subs)) { //обрабатываем все подсхемы
            substate.processDirtyComponents();
        }
    }
```

Ещё на stepInternal мог возникнуть вопрос: а кто собственно добавляет данные в очередь toProcess? 
Это происходит (при обычной работе схемы без вмешательства пользователя) как раз в comp.propagate(this). 
Через множество посредников (например, для Buffer это выглядит так: 
CircuitState -> InstanceComponent (реализация интерфейса Component, все компоненты, кроме проводов и разветвителей, являются им) 
-> InstanceFactory (абстрактный класс, от него наследуются все Factory элементов стандартной библиотеки) -> Buffer -> InstanceState -> Propagator) дело доходит до setValue в Propagator, где и происходит добавление в toProcess

```
void setValue(CircuitState state, Location pt, Value val,
                  Component cause, int delay) {
        if (cause instanceof Wire || cause instanceof Splitter) return;
        if (delay <= 0) {
            delay = 1;
        }
        int randomShift = simRandomShift;
        if (randomShift > 0) { // random noise is turned on
            // multiply the delay by 32 so that the random noise
            // only changes the delay by 3%.
            delay <<= randomShift;
            if (!(cause.getFactory() instanceof SubcircuitFactory)) {
                if (noiseCount > 0) {
                    noiseCount--;
                } else {
                    delay++;
                    noiseCount = noiseSource.nextInt(1 << randomShift);
                }
            }
        }
        toProcess.add(new SetData(clock + delay, setDataSerialNumber,
                state, pt, cause, val));
        /*DEBUGGING - comment out
        Simulator.log(clock + ": set " + pt + " in "
                + state + " to " + val
                + " by " +
                cause + " after " + delay); //*/

        setDataSerialNumber++;
    }
```