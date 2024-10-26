Тут рассказывается в подробностях о работе объектов класса Simulator, PropagatorManager и SimulatorTicker. 


***
# Simulator

У каждого Project (в нем все связанное с текущим проектом лежит) есть Simulator, ответственный за запуск распространения сигнала, отсчет тактов, смену значения и т. д.

Кроме кучи сеттеров и геттеров, а также увеличителей/уменьшателей значений некоторых полей на 1, в Simulator есть ровно две критично важных вещи. Это SimulatorTicker и PropagatorManager. Оба наследуются от Thread.


***
# SimulatorTicker

Тут все просто: он ждет, когда ему нужно будет отсчитать тик, затем он, если прошло нужное время, делает тик (просит Simulator увеличить соответствующее поле ticksRequested на один), иначе проверяет, сколько его попросили сделать тиков через кнопку "один такт" в меню Logisim. 
А затем запрашиваем сколько нужно тиков у Simulator

```
        long lastTick = System.currentTimeMillis();
        while (true) {
            boolean curShouldTick = shouldTick;
            int millis = millisPerTickPhase;
            int ticks = ticksPerTickPhase;
            try {
                synchronized(this) {
                    curShouldTick = shouldTick;
                    millis = millisPerTickPhase;
                    ticks = ticksPerTickPhase;
                    while (!curShouldTick && ticksPending == 0
                            && !complete) {
                        wait(); //если не нужно тики делать и не запрашивались тики из меню лоджисима, то просто ждем
                        curShouldTick = shouldTick;
                        millis = millisPerTickPhase;
                        ticks = ticksPerTickPhase;
                    }
                }
            } catch (InterruptedException e) { }
            
            if (complete) break; //если окно проекта закрывается, то мы завершаем работу
            
            int toTick;
            long now = System.currentTimeMillis();
            if (curShouldTick && now - lastTick >= millis) { //если работает тактовый генератор и пришло время для тика
                toTick = ticks; //то записываем в toTick сколько надо тиков
            } else {
                toTick = ticksPending; //иначе просто смотрим, сколько тиков запросили из меню
            }

            if (toTick > 0) {
                lastTick = now;
                for (int i = 0; i < toTick; i++) {
                    manager.requestTick(); //запрашиваем выполнение тиков у Simulator, который их попросит у PropagatorManager
                }
                synchronized(this) {
                    if (ticksPending > toTick) ticksPending -= toTick;
                    else ticksPending = 0;
                }
                // we fire tickCompleted in this thread so that other
                // objects (in particular the repaint process) can slow
                // the thread down.
            }

            try { //определяем, сколько нужно ждать
                long nextTick = lastTick + millis;
                int wait = (int) (nextTick - System.currentTimeMillis());
                if (wait < 1) wait = 1;
                if (wait > 100) wait = 100;
                Thread.sleep(wait);
            } catch (InterruptedException e) { }
        }
```



***
# PropagatorManager

Именно тут запускается распространение сигнала (вызывается метод Propagate). Подробный листинг кода метода run (тут так проще, чем писать описание, хехе):
```
public void run() {
            while (!complete) { //complete - флаг окончания работы с проектом. Он поднят - заканчиваем исполнение потока
                synchronized(this) {
                    while (!complete && !propagateRequested
                            && !resetRequested && ticksRequested == 0
                            && stepsRequested == 0) {
                        try {
                            wait();
                        } catch (InterruptedException e) { }
                    }
                }

                if (resetRequested) {
                    resetRequested = false;
                    if (propagator != null) propagator.reset(); //сбрасываем все состояние схемы
                    firePropagationCompleted(); //оповещаем об этом
                    //isRunning поднят, если в схеме сейчас включено распространение сигнала (может быть и не включено)
                    propagateRequested |= isRunning;  
                }

                //propagateRequested - флаг, поднимаемый после действия в меню (нажатие кнопки мыши например)
                //ticksRequested - запрошенные из SimulatorTicker такты
                //stepsRequested - шаги, запрашиваемые из меню logisim
                if (propagateRequested || ticksRequested > 0 || stepsRequested > 0) {
                    boolean ticked = false;
                    propagateRequested = false;
                    if (isRunning) {
                        //предположительно, stepPoint нужны для рисования кружочков, которые обозначают "текущее местоположение сигнала", 
                        //когда мы распространяем сигнал с помощью кнопки
                        //"сделать один шаг распространения сигнала по схеме"
                        stepPoints.clear(); 
                        stepsRequested = 0;
                        if (propagator == null) {
                            ticksRequested = 0;
                        } else {
                            ticked = ticksRequested > 0;
                            //doTick() - уменьшаем ticksRequested на один, просим Propagator сделать тик 
                            //(тот в свою очередь пойдет CircuitState и пройдется по всем элементам Clock и изменит их значения)
                            if (ticked) doTick();  
                            do {
                                propagateRequested = false;
                                try {
                                    exceptionEncountered = false;
                                    //распространяем сигнал
                                    propagator.propagate();
                                } catch (Throwable thr) {
                                    thr.printStackTrace();
                                    exceptionEncountered = true;
                                    setIsRunning(false);
                                }
                            } while (propagateRequested);
                            if (isOscillating()) { //обнаружено ли возбуждение?
                                setIsRunning(false);
                                ticksRequested = 0;
                                propagateRequested = false;
                            }
                        }
                    } else { //обработка "одного шага распространения сигнала по схеме" 
                        if (stepsRequested > 0) {
                            if (ticksRequested > 0) {
                                ticksRequested = 1;
                                doTick();
                            }

                            synchronized(this) {
                                stepsRequested--;
                            }
                            exceptionEncountered = false;
                            try {
                                stepPoints.clear();
                                propagator.step(stepPoints);
                            } catch (Throwable thr) {
                                thr.printStackTrace();
                                exceptionEncountered = true;
                            }
                        }
                    }
                    if (ticked) fireTickCompleted();
                    firePropagationCompleted();
                }
            }
        }
```
"Rружочки, которые обозначают "текущее местоположение сигнала"":
![image](https://github.com/user-attachments/assets/a2b87f2f-af86-46c5-a692-0f866aca282d)

Они рисуются при работе с распространением сигнала пошагово или при возникновении возбуждения