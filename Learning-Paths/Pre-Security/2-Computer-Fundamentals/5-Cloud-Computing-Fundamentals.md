# Cloud Computing Fundamentals

Learner notes from my TryHackMe journey on cloud concepts, service/deployment models, and launching instances in a simulated cloud console.

## What I Practiced

* **Why Cloud Computing Matters:** Solves single-machine limits like downtime, lag for distant users, and traffic spikes using shared, scalable infrastructure over the internet.
* **Cloud Benefits & Characteristics:**
  * Scalability and on-demand self-service
  * Pay-as-you-go pricing
  * Built-in security, high availability, and global access
* **Cloud Deployment Types:**
  * **Public Cloud:** Shared infrastructure, cost-effective, easy to scale (common default choice)
  * **Private Cloud:** Dedicated control and compliance (banks, healthcare, government)
  * **Hybrid Cloud:** Combines private and public resources for sensitive data plus burst scaling
* **Cloud Service Models:**
  * **IaaS:** Rent virtual servers, storage, and networking while managing the OS and apps (great when full OS/tool control is needed)
  * **PaaS:** Provider manages infrastructure and OS so you focus on your app
  * **SaaS:** Ready-to-use software over the internet (e.g., Gmail, Zoom)
* **Major Providers & Real-World Use:** AWS, Microsoft Azure, Google Cloud (GCP), Alibaba Cloud, IBM Cloud, and Oracle Cloud power platforms like Netflix, Spotify, and Instagram.
* **Deploying & Managing EC2 Instances in the Lab:**
  * Selected region `us-east-1 (N. Virginia)`
  * Created `application-interface` (`t3.micro`, `10.0` credits/month)
  * Created `study-machine-1` and `study-machine-2` (`m5.large`, `70.0` credits/month each)
  * Observed how stopping unused VMs lowers running costs (`Only running VMs add cost`)[cite: 32, 33, 34, 35]

### Creating Instances & Reviewing Costs

<p align="center">
  <img src="screenshots/pc7.png" alt="Selecting Region and Creating application-interface (t3.micro)" width="700"/>
</p>

<p align="center">
  <img src="screenshots/pc8.png" alt="Creating study-machine-1 (m5.large) in Cloud Console" width="700"/>
</p>

<p align="center">
  <img src="screenshots/pc9.png" alt="Creating study-machine-2 (m5.large) in Cloud Console" width="700"/>
</p>

<p align="center">
  <img src="screenshots/pc10.png" alt="Running Instances and Monthly Credit Costs" width="700"/>
</p>[cite: 32, 33, 34, 35]

## Quick Checks

* **Handles unexpected traffic spikes:** Scalability.
* **Most common cloud deployment model:** Public cloud.
* **Best service model when focusing only on app development:** PaaS.
* **Total running cost if `study-machine-1` and `study-machine-2` are stopped:** `10.0` credits/month (only `application-interface` at `t3.micro` is running)[cite: 34, 35].
* **Monthly cost of an `m5.large` EC2 instance:** `70` credits/month (`70.0`)[cite: 32, 33, 35].
* **Total cost if only the newly created instances (`application-interface`, `study-machine-1`, `study-machine-2`) are running:** `150` credits/month (`10 + 70 + 70`)[cite: 32, 33, 34, 35].
* **Total running cost if a third `t3a.small` study machine is added:** `[ADD t3a.small CREDIT RATE FROM CONSOLE]` + `150` credits/month (`[TOTAL]`).