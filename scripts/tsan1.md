cmake --preset=tsan

########################################################################################################3

TSAN_OPTIONS=second_deadlock_stack=1  ctest -R test-dbus-daemon --output-on-failure

  Mutex M1 acquired here while holding mutex M0 in main thread:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0x85856) (BuildId: 78f599fb11ad9d04ecd2b6ce39220d6b490ef0e5)

    Hint: use TSAN_OPTIONS=second_deadlock_stack=1 to get more informative warning message

  Mutex M2 acquired here while holding mutex M1 in main thread:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0x85856) (BuildId: 78f599fb11ad9d04ecd2b6ce39220d6b490ef0e5)

  Mutex M0 acquired here while holding mutex M2 in main thread:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0x85856) (BuildId: 78f599fb11ad9d04ecd2b6ce39220d6b490ef0e5)

########################################################################################################3

TSAN_OPTIONS=second_deadlock_stack=1  ctest -R test-privserver-client --output-on-failure
WARNING: ThreadSanitizer: lock-order-inversion (potential deadlock) (pid=1413648)
  Cycle in lock order graph: M0 (0x720c00000120) => M1 (0x720c00000480) => M0

WARNING: ThreadSanitizer: lock-order-inversion (potential deadlock) (pid=1419929)
  Cycle in lock order graph: M0 (0x720c00000120) => M1 (0x720c00000480) => M0

  Mutex M1 acquired here while holding mutex M0 in main thread:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0xab98a) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #2 _dbus_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-threads.c:128 (libdbus-1.so.3+0x72da8) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #3 _dbus_connection_new_for_transport /data/pub_data/sources/dbus/dbus/dbus-connection.c:1363 (libdbus-1.so.3+0x27371) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #4 connection_try_from_address_entry /data/pub_data/sources/dbus/dbus/dbus-connection.c:1838 (libdbus-1.so.3+0x286ee) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #5 _dbus_connection_open_internal /data/pub_data/sources/dbus/dbus/dbus-connection.c:1899 (libdbus-1.so.3+0x28b09) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #6 dbus_connection_open /data/pub_data/sources/dbus/dbus/dbus-connection.c:2639 (libdbus-1.so.3+0x2a99c) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #7 internal_bus_get /data/pub_data/sources/dbus/dbus/dbus-bus.c:477 (libdbus-1.so.3+0x228cc) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #8 dbus_bus_get /data/pub_data/sources/dbus/dbus/dbus-bus.c:562 (libdbus-1.so.3+0x22a6f) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #9 open_shutdown_private_connection /data/pub_data/sources/dbus/test/name-test/test-privserver-client.c:87 (test-privserver-client+0x706f) (BuildId: 3732db5930db811554d2c80a44ac2de647a8fded)
    #10 main /data/pub_data/sources/dbus/test/name-test/test-privserver-client.c:168 (test-privserver-client+0x7556) (BuildId: 3732db5930db811554d2c80a44ac2de647a8fded)

  Mutex M0 previously acquired by the same thread here:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0xab98a) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #2 _dbus_lock /data/pub_data/sources/dbus/dbus/dbus-threads.c:348 (libdbus-1.so.3+0x7347b) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #3 internal_bus_get /data/pub_data/sources/dbus/dbus/dbus-bus.c:431 (libdbus-1.so.3+0x226c2) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #4 dbus_bus_get /data/pub_data/sources/dbus/dbus/dbus-bus.c:562 (libdbus-1.so.3+0x22a6f) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #5 open_shutdown_private_connection /data/pub_data/sources/dbus/test/name-test/test-privserver-client.c:87 (test-privserver-client+0x706f) (BuildId: 3732db5930db811554d2c80a44ac2de647a8fded)
    #6 main /data/pub_data/sources/dbus/test/name-test/test-privserver-client.c:168 (test-privserver-client+0x7556) (BuildId: 3732db5930db811554d2c80a44ac2de647a8fded)

  Mutex M0 acquired here while holding mutex M1 in main thread:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0xab98a) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #2 _dbus_lock /data/pub_data/sources/dbus/dbus/dbus-threads.c:348 (libdbus-1.so.3+0x7347b) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #3 _dbus_bus_notify_shared_connection_disconnected_unlocked /data/pub_data/sources/dbus/dbus/dbus-bus.c:392 (libdbus-1.so.3+0x2250b) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #4 notify_disconnected_unlocked /data/pub_data/sources/dbus/dbus/dbus-connection.c:4213 (libdbus-1.so.3+0x2f70d) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #5 _dbus_connection_get_dispatch_status_unlocked /data/pub_data/sources/dbus/dbus/dbus-connection.c:4289 (libdbus-1.so.3+0x2fa50) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #6 _dbus_connection_close_possibly_shared_and_unlock /data/pub_data/sources/dbus/dbus/dbus-connection.c:2891 (libdbus-1.so.3+0x2b430) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #7 _dbus_connection_close_possibly_shared /data/pub_data/sources/dbus/dbus/dbus-connection.c:1966 (libdbus-1.so.3+0x29011) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #8 close_connection_on_shutdown /data/pub_data/sources/dbus/dbus/dbus-connection.c:1549 (libdbus-1.so.3+0x27af1) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #9 shared_connections_shutdown /data/pub_data/sources/dbus/dbus/dbus-connection.c:1583 (libdbus-1.so.3+0x27bbf) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #10 dbus_shutdown /data/pub_data/sources/dbus/dbus/dbus-memory.c:897 (libdbus-1.so.3+0x905ff) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #11 main /data/pub_data/sources/dbus/test/name-test/test-privserver-client.c:170 (test-privserver-client+0x755b) (BuildId: 3732db5930db811554d2c80a44ac2de647a8fded)

  Mutex M1 previously acquired by the same thread here:
    #0 pthread_mutex_lock <null> (libtsan.so.2+0x60b5a) (BuildId: b5c99e8ceaf9098eb9a01fcfcc35ece8603116df)
    #1 _dbus_platform_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-sysdeps-pthread.c:159 (libdbus-1.so.3+0xab98a) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #2 _dbus_rmutex_lock /data/pub_data/sources/dbus/dbus/dbus-threads.c:128 (libdbus-1.so.3+0x72da8) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #3 _dbus_connection_close_possibly_shared /data/pub_data/sources/dbus/dbus/dbus-connection.c:1965 (libdbus-1.so.3+0x28f8f) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #4 close_connection_on_shutdown /data/pub_data/sources/dbus/dbus/dbus-connection.c:1549 (libdbus-1.so.3+0x27af1) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #5 shared_connections_shutdown /data/pub_data/sources/dbus/dbus/dbus-connection.c:1583 (libdbus-1.so.3+0x27bbf) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #6 dbus_shutdown /data/pub_data/sources/dbus/dbus/dbus-memory.c:897 (libdbus-1.so.3+0x905ff) (BuildId: a84526607a40f860daaad7218fba1ca329a24d0b)
    #7 main /data/pub_data/sources/dbus/test/name-test/test-privserver-client.c:170 (test-privserver-client+0x755b) (BuildId: 3732db5930db811554d2c80a44ac2de647a8fded)

