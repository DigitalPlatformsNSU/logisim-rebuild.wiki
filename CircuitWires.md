Здесь описывается процесс обработки проводов.

Начнем с processDirtyPoint

```Java
void processDirtyPoints() {
        HashSet<Location> dirty = new HashSet<Location>(dirtyPoints);
        dirtyPoints.clear();
        if (circuit.wires.isMapVoided()) {//это верно после изменений схемы или при самом первом шаге распространения
            try {
                dirty.addAll(circuit.wires.points.getSplitLocations());
            } catch (ConcurrentModificationException e) {
                // try again...
                try {
                    Thread.sleep(1);
                } catch (InterruptedException e2) {
                }
                e.printStackTrace();
            }
        }
        if (!dirty.isEmpty()) {
            circuit.wires.propagate(this, dirty);
        }

        CircuitState[] subs = new CircuitState[substates.size()];
        for (CircuitState substate : substates.toArray(subs)) {
            substate.processDirtyPoints();
        }
    }
```

propagate проводов:

```Java
void propagate(CircuitState circState, Set<Location> points) {
        BundleMap map = getBundleMap();//о нем ниже
        HashSet<WireThread> dirtyThreads = new HashSet<WireThread>(); // affected threads

        // get state, or create a new one if current state is outdated
        State s = circState.getWireData();
        if (s == null || s.bundleMap != map) {
            // if it is outdated, we need to compute for all threads
            s = new State(map);
            for (WireBundle b : map.getBundles()) {
                WireThread[] th = b.threads;
                if (b.isValid() && th != null) {
                    for (WireThread t : th) {
                        dirtyThreads.add(t);
                    }
                }
            }
            circState.setWireData(s);
        }

        // determine affected threads, and set values for unwired points
        for (Location p : points) {
            WireBundle pb = map.getBundleAt(p);
            if (pb == null) { // point is not wired
                circState.setValueByWire(p, circState.getComponentOutputAt(p));
            } else {
                WireThread[] th = pb.threads;
                if (!pb.isValid() || th == null) {
                    // immediately propagate NILs across invalid bundles
                    HashSet<Location> pbPoints = pb.points;
                    if (pbPoints == null) {
                        circState.setValueByWire(p, Value.NIL);
                    } else {
                        for (Location loc2 : pbPoints) {
                            circState.setValueByWire(loc2, Value.NIL);
                        }
                    }
                } else {
                    for (WireThread t : th) {
                        dirtyThreads.add(t);
                    }
                }
            }
        }

        if (dirtyThreads.isEmpty()) return;

        // determine values of affected threads
        HashSet<ThreadBundle> bundles = new HashSet<ThreadBundle>();
        for (WireThread t : dirtyThreads) {
            Value v = getThreadValue(circState, t);//получаем значение отдельного бита в проводе
            s.thr_values.put(t, v);
            bundles.addAll(t.getBundles());
        }

        // now propagate values through circuit
        for (ThreadBundle tb : bundles) {
            WireBundle b = tb.b;

            Value bv = null;
            if (!b.isValid() || b.threads == null) {
                ; // do nothing
            } else if (b.threads.length == 1) {
                bv = s.thr_values.get(b.threads[0]);
            } else {
                Value[] tvs = new Value[b.threads.length];
                boolean tvs_valid = true;
                for (int i = 0; i < tvs.length; i++) {
                    Value tv = s.thr_values.get(b.threads[i]);
                    if (tv == null) {
                        tvs_valid = false;
                        break;
                    }
                    tvs[i] = tv;
                }
                if (tvs_valid) bv = Value.create(tvs);
            }

            if (bv != null) {
                for (Location p : b.points) {
                    circState.setValueByWire(p, bv);//здесь компоненты, связанные с проводом, добавляются в грязные
                }
            }
        }
    }
```

bundleMap - это представление проводов для симуляции схемы. Именно тут содержатся объединенные связанные провода (WireBundle), информация о IncompabilityData (когда битности портов, связанных проводом, не совпадают) и так далее