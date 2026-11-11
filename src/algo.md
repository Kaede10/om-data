### 功能总结

该 `ServiceManager` 是一个**服务实例管理与任务调度模拟器**，主要用于模拟多个服务实例在不同时间点的生命周期状态及任务执行过程。其核心功能模块如下：

#### 1. 服务实例生命周期管理
*   **注册 (`register`)**：
    *   创建新的服务实例，可以重新注册已经彻底销毁的实例。
    *   若实例已存在，或者有正在运行 + 排队的任务，注册失败。
*   **注销 (`unregister`)**：
    *   若实例不存在，则注销失败。
    *   若实例存在，且有正在运行 + 排队的任务，注销成功，但是不清空任务队列，也不允许转发新任务到实例处理，等当前队列任务处理完成后彻底销毁。
    *   若实例存在，且没有有正在运行 + 排队的任务，注销成功，后彻底销毁。

#### 2. 任务调度与路由 (`route`)
*   **任务分配**：将新任务分配给特定的服务实例。
*   **调度策略**：
    *   **负载均衡**：优先选择当前**等待队列最短**的活跃实例。
    *   **确定性选择**：若多个实例等待队列长度相同，选择 `instance_id` **最小**的实例。
    *   **并发模型**：多个实例可并发执行，但单个实例内部的任务是**串行执行**的。

#### 3. 时间推进与状态模拟
*   **底层引擎**：负责根据当前时间戳，更新所有实例的任务状态。
*   **任务状态转换**：
    *   **已完成**
    *   **处理中**
    *   **等待中**
*   **串行约束**：单个实例内的下一个任务必须等待前一个任务完成后才能开始。

#### 4. 系统状态查询 (`query`)
*   **实时统计**：返回当前时刻系统累计的任务状态分布（包括已经销毁的实例）。
*   **统计维度**：
    *   **Finished**：已完成的任务总数。
    *   **Processing**：正在执行中的任务数量。
    *   **Waiting**：等待执行的任务数量。

```
class ServiceManager:
    def __init__(self):
        pass

    def register(self, timestamp: int, service_instance_id: int) -> bool:
        return False


    def unregister(self, timestamp: int, service_instance_id: int) -> bool:
        return False

    def route(self, timestamp: int, duration: int) -> int:
        return 0

    # 返回值元素为 [finishedNum, processingNum, waitingNum]
    def query(self, timestamp: int) -> List:
        ans = [0, 0, 0]
        return ans
```
