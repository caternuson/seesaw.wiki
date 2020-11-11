# Add new register
* Summary of files modified:
  * `Makefile`
  * `include/RegisterMap.h`
  * `include/event.h`
  * `include/hsm_id.h`
  * `source/Delegate.cpp`
  * `source/System.cpp`
  * `source/event.cpp`
  * `source/main.cpp`
  * `include/Foo.h`
  * `source/Foo.cpp`
* Create new `#define`s in `RegisterMap.h`
  * base register value = `SEESAW_FOO_BASE`
  * function register value(s) = `SEESAW_FOO_SOMEFUNC`
* Add to enums in `hsm_id.h`
  * the first one is used as unique id, `AO_FOO`
  * the second one is used for interrupt priority, `PRIO_FOO`
* Create new read/write event classes and add to `event.h`
  * Derive from `Evt`
  * read = `FooReadRegReq(uint8_t requesterId, uint8_t reg, Fifo *dest)`
  * write = `FooWriteRegReq(uint8_t reg, int32_t value)`
* Add call to start evt in `System.cpp`
  * Look in `System::Starting()`
* Add command entries to enum in `event.h`, ex:
  * `FOO_START_REQ`
  * `FOO_STOP_REQ`
  * `FOO_READ_REG_REQ`
  * `FOO_WRITE_REG_REQ`
* Add event entries to `eventName` table in`event.cpp`, ex:
  * `"FOO_READ_REG_REQ"`
  * `"FOO_WRITE_REG_REQ"`

* Add to switch in `Delegate.cpp`, see `case DELEGATE_PROCESS_COMMAND:{` clause
  * Basic action is to create and broadcast a new event (`Evt`)
```cpp
case SEESAW_FOO_BASE:{
  Evt *evt = new FooReadRegReq(req.getRequesterId(), lowByte, req.getFifo());
  QF::PUBLISH(evt, me);
  break;
}
```
* Create `Foo.h` and `Foo.cpp` to define class
  * Derive from `QActive`
  * add new file to Makefile
* Create instances in `main.cpp` and call `.Start()`