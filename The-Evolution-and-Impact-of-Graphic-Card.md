## Introduction:

In 1987, IBM released the first Graphics Processing Unit (GPU), the IBM 8514. The IBM 8514 could integrate fixed-function 2D primitives directly into electronic hardware. This GPU revolutionized graphical capabilities for computing devices of its time. Graphic cards are a specialized electronic circuit designed to accelerate the creation and rendering of images, videos, and 3D graphics. It works alongside the CPU (Central Processing Unit) to handle graphical tasks efficiently, freeing up the CPU for other computations. Today, we can see the importance of GPUs in various fields, including gaming, AI/ML applications, Computer Vision, High-Performance Computing, and Data Science. GPUs are irreplaceable and drive innovation in technology and the sciences. 

## Components/Architecture & Function:
![gpu-architecture](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/77120123/1a8c0572-f3c7-4b85-997d-dd0382cffe30)

`Fig 1. GPU architecture`

A GPU device contains several processor clusters (PC), each containing streaming multiprocessors (SM). Each SM accommodates a layer-1 instruction cache layer with its associated cores. Typically, one SM uses a dedicated layer-1 cache and a shared layer-2 cache before pulling data from global GDDR-5 (or GDDR-6 in newer GPU models) memory. Its architecture is tolerant of memory latency. Cache memory is a high-speed, small-sized volatile memory located between the CPU and main memory, designed to store frequently accessed data and instructions to expedite CPU operations. A GPU works with fewer and relatively small memory cache layers than a CPU. The reason is that a GPU has more transistors dedicated to computation, meaning it cares less about how long it takes to retrieve data from memory. The potential memory access ‘latency’ is masked if the GPU has enough computations at hand, keeping it busy.

A graphics card's primary function is to render and display images on a monitor or screen. It processes data from the CPU and converts it into signals that can be displayed as images. This includes rendering 2D graphics for applications like web browsers and office software and complex 3D graphics for video games, simulations, and professional design software.

## Effectiveness/Importance:

A graphics card's effectiveness is typically measured by its performance in rendering graphics, which includes factors such as rendering speed, image quality, and compatibility with various software and hardware configurations. High-performance graphics cards can render complex scenes at high resolutions and frame rates, providing a smooth and immersive experience for users. Additionally, graphics cards with advanced features like ray tracing and tensor cores can enhance visual fidelity and realism in games and other applications.

## Types of GPUs:

While GPU and graphics card (or video card) are often used interchangeably, there is a subtle distinction between these terms. Much like a motherboard containing a CPU, a graphics card is an add-in board incorporating the GPU. This board also includes the components required to allow the GPU to function and connect to the rest of the system. GPUs come in two basic types: integrated and discrete. An integrated GPU does not come on its separate card at all and is instead embedded alongside the CPU. A discrete GPU is a distinct chip mounted on its circuit board and typically attached to a PCI Express slot. A CPU equipped with a fully integrated GPU directly on its motherboard enables the creation of thinner and lighter computing systems while lowering power consumption and overall system costs. However, in cases where resource-intensive applications with significant performance demands are involved, a discrete GPU, also known as a dedicated graphics card, proves more effective. These GPUs enhance processing power, albeit at the expense of increased energy consumption and heat generation. Discrete GPUs typically necessitate dedicated cooling systems to ensure optimal performance.

Similarly, another comparison between types of GPUs is consumer and professional-grade graphics cards. Consumer-grade graphics cards cater to mainstream users and gamers, prioritizing affordability and performance for gaming and entertainment purposes. Professional-grade graphics cards are optimized for demanding tasks such as CAD (Computer-Aided Design), 3D rendering, and content creation, offering enhanced precision, reliability, and compatibility with professional software suites. 

## GPUs in AI

The demand for GPUs in AI and matrix computation is due to several key factors, such as data size, that have reshaped their design and production landscape. At first, AI applications needed a computing infrastructure capable of handling large amounts of data while executing complex mathematical computations. Traditional CPUs struggled to meet AI algorithms' performance requirements, which rely heavily on matrix operations such as convolutions and multiplications. Armed with optimized architecture and parallel processing power, GPUs became used more frequently in AI, specifically for matrix computation. 

Today, most GPUs are designed for AI and matrix computation applications. They are equipped with specialized hardware components and optimized architectures tailored to accelerate key operations in AI algorithms. For example, NVIDIA GPUs released Tensor Cores, which is dedicated hardware support for tensor operations and is foundational to deep learning frameworks such as TensorFlow and PyTorch. Additionally, advancements in-memory technologies, such as High-Bandwidth Memory (HBM) and Graphics Double Data Rate (GDDR) memory, ensure high-throughput data access, which is crucial for efficiently feeding large datasets to AI models.

Furthermore, GPU production has shifted to meet the growing demand for AI applications. GPU manufacturers have ramped up production and introduced specialized product lines optimized specifically for AI workloads. These GPUs boast higher computing capabilities, increased memory capacities, and enhanced support for popular AI frameworks, facilitating faster training times and improved inference performance. As a result, GPUs have become indispensable tools for researchers, data scientists, and developers working on AI-driven solutions, driving innovation and advancements in artificial intelligence.

## Conclusion 

In conclusion, since the advent of the first Graphics Processing Unit (GPU) in 1987, graphic cards have played a pivotal role in transforming computing capabilities. They have evolved into specialized electronic circuits accelerating image, video, and 3D graphics creation and rendering, working synergistically with CPUs across various fields. From gaming to AI/ML applications, computer vision, high-performance computing, and data science, GPUs are indispensable drivers of innovation. Their architecture, from integrated to discrete, caters to diverse performance demands, offering rendering speed, image quality, and compatibility. As technology advances, graphic cards propel advancements, enabling richer, more immersive digital experiences across industries.

### Works Cited:

* https://core.vmware.com/resource/exploring-gpu-architecture%23section4&sa=D&source=docs&ust=1707800924567471&usg=AOvVaw2DLRuv54vWaS53E7oVkrj1 

* https://www.intel.com/content/www/us/en/products/docs/processors/what-is-a-gpu.html%23:~:text%3DGPUs%2520come%2520in%2520two%2520basic,to%2520a%2520PCI%2520Express%2520slot&sa=D&source=docs&ust=1707802032086846&usg=AOvVaw37MPJv3ik-k1KlEl6K5bQw

* https://aws.amazon.com/what-is/gpu/