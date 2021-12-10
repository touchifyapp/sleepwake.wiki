`sleepwake` allows to automatically wake up the system after a given period of time. It can also put the system to sleep or hibernate mode. However, the utility itself needs to be run at a specific time to allow the computer to sleep automatically and wake up every day/week.

This guide will show you how to setup `sleepwake` to automatically put the computer to hibernate mode every day at 8:00pm and automatically wake up at 7:00am. To achieve this behavior, we will use the `Task Scheduler`.

# Open Task Scheduler

1. Click on `windows`
2. Enter `Task Scheduler`
3. Click `Enter`

# Create a task

In the `Task Scheduler`:
1. Click on `Create a Task` on the right panel
2. On the `General` tab, enter a `Name`
3. On the `Triggers` tab, click on `New`
    - Select `Every day`
    - Set `Start` hour to `8:00pm`
    - Click `OK`
4. On the `Actions` tab, click on `New`
    - Click on `Browse`
    - Select the path to `sleepwake.exe`
    - On `Add arguments`, enter `-w 11:00 -h`
    - Click `OK`
5. Click `OK`