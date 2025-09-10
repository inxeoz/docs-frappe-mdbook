# Kill Frappe Process

## Problem Description

Sometimes it happens that the frappe process is running in background and we don't have access to it.

When you try to run `bench start`, you might get this type of error because of background running frappe process:

```
17:25:27 redis_cache.1 | 99370:M 08 Sep 2025 17:25:27.676 # Warning: Could not create server TCP listening socket 127.0.0.1:13000: bind: Address already in use
17:25:27 redis_queue.1 | 99372:M 08 Sep 2025 17:25:27.676 # Warning: Could not create server TCP listening socket 127.0.0.1:11000: bind: Address already in use
17:25:27 system        | socketio.1 stopped (rc=-15)
17:25:27 system        | redis_queue.1 stopped (rc=1)
17:25:27 system        | watch.1 stopped (rc=-15)
```

## Solution: Find and Kill the Process

### Step 1: Find which ports are in use
```bash
bench start | grep port
```

Example output:
```
[inxeoz@manjaro-i3 | prob | 05:31:12 PM]$ bench start | grep port
17:31:18 redis_cache.1 | 102389:M 08 Sep 2025 17:31:18.457 * Running mode=standalone, port=13000.
17:31:18 redis_cache.1 | 102389:M 08 Sep 2025 17:31:18.457 # Failed listening on port 13000 (tcp), aborting.
17:31:18 redis_queue.1 | 102391:M 08 Sep 2025 17:31:18.458 * Running mode=standalone, port=11000.
17:31:18 redis_queue.1 | 102391:M 08 Sep 2025 17:31:18.458 # Failed listening on port 11000 (tcp), aborting.
```

### Step 2: Find process ID using these ports

For each port, run:
```bash
sudo lsof -t -i :PORT_NUMBER
```

### Step 3: Kill the process
```bash
sudo kill PID
```

Replace `PID` with the actual process ID returned by the lsof command.