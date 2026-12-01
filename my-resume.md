
# Won Jun Lee

**Ph.D. Candidate in Electrical and Computer Engineering, Purdue University**

## Profile

Ph.D. candidate in scheduling and resource allocation for wireless and networked systems. Develops provably optimal, low-complexity scheduling policies (stochastic optimization / MDP) for multi-channel communication and multi-sensor estimation, and turns the optimal policy’s structure into scalable algorithms validated in MATLAB and Python.

## Contact Details

- Location: West Lafayette, IN, USA
- Phone: +1-765-409-7003
- Email: [lee4108@purdue.edu](mailto:lee4108@purdue.edu)
- LinkedIn: [linkedin.com/in/wjlee95](https://linkedin.com/in/wjlee95)
- Website: [wonjun-lee95.github.io](https://wonjun-lee95.github.io)
- CV: [WJLEE_CV.pdf](https://wonjun-lee95.github.io/WJLEE_CV.pdf) · Resume: [WJLEE_Resume.pdf](https://wonjun-lee95.github.io/WJLEE_Resume.pdf) · Thesis Abstract: [thesis_abstract.pdf](https://wonjun-lee95.github.io/thesis_abstract.pdf)

## Education

### [Purdue University](https://engineering.purdue.edu/~chihw/)

West Lafayette, IN, U.S.

**Ph.D. Candidate, Electrical and Computer Engineering**  
Aug 2021 – Exp. May 2027

- Advisor: Prof. Chih-Chun Wang
- GPA: 3.81/4.0

### Yonsei University

Seoul, South Korea

**B.S., Electrical and Electronics Engineering**  
Mar 2015 – Feb 2021

- GPA: 3.84/4.0

## Research Experience

### [Prof. Chih-Chun Wang's Lab](https://engineering.purdue.edu/~chihw/)

Purdue University, West Lafayette, IN, U.S.

**Research Assistant**  
Aug 2021 – Present

**AoI-Optimal Scheduling and Resource Allocation for Multi-Channel Wireless Systems → [C2, J1]**

Studied how a source should schedule updates over multiple heterogeneous channels with different random delays, costs, and erasure probabilities to keep the destination's information fresh, as measured by the Age of Information (AoI).

- Formulated the joint problem of deciding when to send an update and through which channel as a semi-Markov decision process (SMDP). Captured two tightly coupled decisions that depend intricately on the attributes of every channel.
- Showed that the optimal waiting time and channel selection both follow a water-filling structure without erasures. Developed an algorithm that reduces policy computation from O(N³) to O(N). Extended the solution to erasures, where the structure is preserved if the source must keep its chosen channel after an erasure but no longer holds if the source may opportunistically switch to a new channel after each erasure.

**Cost-Aware Multi-Sensor Scheduling for Remote Estimation under Correlated Noise → [C3, J2]**

Studied how to schedule multiple sensors with correlated noise for accurate remote estimation at a low energy cost.

- Identified that an update from one sensor can also reduce the estimation error of the others under correlated noise. Modeled a scheduling problem in which only one packet is sent at a time and each transmission consumes energy.
- Relaxed the problem to continuous time with asynchronous periodic schedulers. Designed near-optimal periodic sensor schedules with a closed-form expression of the average estimation error. Achieved significant gains over correlation-oblivious baselines. Currently extending the framework to an explicit energy budget and large sensor networks.

### [Digital Communications Lab](http://dcl.yonsei.ac.kr)

Yonsei University, South Korea

**Undergraduate Research Intern**  
Jan – Jun 2020

**5G Network Performance Benchmarking in Heterogeneous Environments**

- Built an Android network-analysis application (UDP socket programming) to measure end-to-end latency and throughput in heterogeneous 5G/Wi-Fi environments. Implemented UDP hole punching for real-world connectivity benchmarking.

### High Dimensional Signal Processing Lab

Yonsei University, South Korea

**Undergraduate Research Intern**  
Jul – Aug 2019

**DNN Classification Logic Analysis → [C1]**

- Assisted in analyzing decision boundaries of deep neural network classifiers.

## Publications

- [J2] W. J. Lee and C.-C. Wang, “Near-optimal periodic scheduling of correlated sensors for energy-constrained remote estimation,” in preparation, to be submitted to IEEE Transactions on Networking.
- [J1] W. J. Lee and C.-C. Wang, “AoI-optimal multi-channel scheduling for single-user random-delay update systems,” submitted to IEEE Transactions on Networking (manuscript no. TNET-2026-01263), Nov. 2026.
- [C3] W. J. Lee and C.-C. Wang, “Cost-aware sensor scheduling for multi-sensor remote estimation under correlated noise,” submitted to IEEE Int. Conf. on Communications (ICC), 2027.
- [C2] W. J. Lee and C.-C. Wang, [“AoI-optimal scheduling for arbitrary K-channel update-through-queue systems,”](https://engineering.purdue.edu/~chihw/pub_pdf/24C_AoI_multi.pdf) in Proc. IEEE Int. Symp. on Information Theory (ISIT), 2024, pp. 957–962.
- [C1] J. Kim, S. Woo, W. J. Lee, D. Kim, and C. Lee, [“Analyzing decision polygons of DNN-based classification methods,”](https://www.scitepress.org/Papers/2020/98882/98882.pdf) in Proc. 17th Int. Conf. Informatics in Control, Automation and Robotics (ICINCO), 2020, pp. 112–119.

## Professional Service

- Reviewer, 2027 IEEE Wireless Communications and Networking Conference (WCNC)
- Reviewer, 2026 IEEE International Symposium on Information Theory (ISIT)

## Technical Skills

- Wireless: 5G/6G Resource Allocation, MAC Scheduling, Age of Information
- Modeling & Optimization: MDPs, Stochastic Control, Convex Optimization, Probability, Information Theory
- Programming: MATLAB, Python (NumPy, PyTorch), C, Java

## Honors and Scholarships

- Ross Fellowship, Purdue University, 2021–2025
- Student Travel Grant, IEEE International Symposium on Information Theory (ISIT), 2024
- Dean’s List and Honors Scholarship, Yonsei University, 2015–2016, 2019–2020

## Military Experience

### KATUSA (Korean Augmentation to the United States Army)

Seoul, South Korea

**Sergeant**  
Mar 2017 – Dec 2018

- Served as Information Management Officer (MOS 25B, IT Specialist) at the USFK Public Affairs Office, supporting mission-critical IT operations. Led 6 soldiers as a squad leader, managing ~100 workstations and coordinating ROK–U.S. technical operations during international joint military exercises (Ulchi-Freedom Guardian 2017, Foal Eagle 2018).
