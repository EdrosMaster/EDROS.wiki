Event-Driven Real-Time Operating System
The operating system introduced here has significant differences when compared to other conventional RTOSs. First of all, because, as shown in figure 1, the so called kernel is only a small part of what EDROS provides to the application developer. In fact, by taking of this approach,  the system kernel becomes almost inaccessible to the application and a high degree of decoupling between application and operating system is achieved. 
In very special situations, the application designer can use system resources by calling system driver functions. These functions are accessible to the application but their use should be avoided  as much as possible.





















All the code provided by EDROS is intensively tested and may provide a lot of useful programming resources to save many hours of coding workload. The vast majority of the public code available to the EDROS applications developers is provided as classes. Due to the benefits of this “class encapsulation” approach, code can be ported safely to the user application with very little chance of side effects.