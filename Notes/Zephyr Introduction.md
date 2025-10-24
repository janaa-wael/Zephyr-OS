### **1. Introduction**

- **RTOS (Real-Time Operating System)** is essential for **modern embedded systems** due to their increasing complexity and connectivity (e.g., WiFi, Bluetooth, USB, encryption).
- Writing software **on bare metal** (without an OS) is no longer practical for advanced applications.
- An RTOS provides:
    - **Abstraction layer** → Simplifies development.
    - **Common services** → Scheduling, task management, synchronization, etc.
    - Allows developers to focus on the **application logic** instead of low-level implementation.
- This tutorial focuses on **using Zephyr RTOS** (not its internal workings).

### **2. Why Zephyr?**

- **Zephyr RTOS** is a **modern**, **open-source** RTOS supporting **multiple MCU architectures**.
- It includes **core kernel features**:
    - Threads
    - Semaphores
    - Mutexes
    - Timers
- Comparable to **FreeRTOS**, but Zephyr aims to make working with kernel objects **more intuitive**.

### **3. Open Source Nature**

- Zephyr is **backed by the Linux Foundation**, not a private company.
- Competing RTOSes:
    - **FreeRTOS** → Backed by Amazon
    - **Azure RTOS** → Backed by Microsoft
    - **MbedOS** → Backed by ARM
- This means Zephyr avoids **vendor lock-in**.
- Its **open nature** has accelerated community growth — visible through **GitHub contribution comparisons**:
    - Zephyr → High number of contributions
    - FreeRTOS → Moderate
    - Azure RTOS → Lower


### **4. Kconfig System**

- **Kconfig** is a powerful configuration and build system.
- Originates from **embedded Linux**.
- Allows fine control over:
    - Kernel features to include/exclude. 
    - Optimizing memory footprint.
- Enables developers to **customize the RTOS build** for specific applications.

### **5. Real-World Usage**

Companies using Zephyr in real products:
- **Teenage Engineering** – [video]
- **Byte Lab** – [blog]
- **Golioth** – [blog]
- **Antmicro** – [blog]
    
### **6. Summary**

|Feature|Description|
|---|---|
|**Type**|Open-source RTOS|
|**Backed by**|Linux Foundation|
|**Supports**|Many MCU architectures|
|**Key Features**|Threads, semaphores, mutexes, timers|
|**Build System**|Kconfig (customizable, reduces footprint)|
|**Advantage**|No vendor lock-in, strong community support|