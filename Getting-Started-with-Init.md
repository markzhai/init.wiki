Getting Started with Init

# Init
```java
// The library needs application context to get process information.
Init.init(this);
```
Or init with project's custom log.
```java
// Enables custom log component, logProxy should implement cn.zhaiyifan.init.ILog
Init.init(this, logProxy);
```

# Create task
```java
// Create task named “task1”
        Task task1 = new Task("task1") {

            @Override
            protected void start() {
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }

            @Override
            public boolean runOnProcess(String processName) {
                return processName.equals("cn.zhaiyifan.init");
            }
        };
```