---
date: 2026-03-03
type: note
tags:
  - azure
draft: false
related:
  - "[[Azure Fundamentals MOC]]"
---
The cloud models define the deployment type of cloud resources. The three main cloud models are: private, public, and hybrid.
	Các mô hình điện toán đám mây xác định loại hình triển khai tài nguyên đám mây. Ba mô hình điện toán đám mây chính là: Private cloud, Public cloud và Hybrid cloud.

# Private cloud
A private cloud is, in some ways, the natural evolution from a corporate datacenter. It’s a cloud (delivering IT services over the internet) that’s used by a single entity. Private cloud provides much greater control for the company and its IT department. However, it also comes with greater cost and fewer of the benefits of a public cloud deployment. Finally, a private cloud may be hosted from your on site datacenter. It may also be hosted in a dedicated datacenter offsite, potentially even by a third party that has dedicated that datacenter to your company.
	Private cloud, theo một số khía cạnh, là sự phát triển tự nhiên từ trung tâm dữ liệu của doanh nghiệp. Đó là một đám mây (cung cấp dịch vụ CNTT qua internet) được sử dụng bởi một thực thể duy nhất. Private cloud cung cấp khả năng kiểm soát lớn hơn nhiều cho công ty và bộ phận CNTT của công ty. Tuy nhiên, nó cũng đi kèm với chi phí cao hơn và ít lợi ích hơn so với việc triển khai public cloud. Cuối cùng, Private cloud có thể được lưu trữ từ trung tâm dữ liệu tại chỗ của bạn. Nó cũng có thể được lưu trữ trong một trung tâm dữ liệu chuyên dụng bên ngoài, thậm chí có thể bởi một bên thứ ba đã dành riêng trung tâm dữ liệu đó cho công ty của bạn.
# Public cloud
A public cloud is built, controlled, and maintained by a third-party cloud provider. With a public cloud, anyone that wants to purchase cloud services can access and use resources. The general public availability is a key difference between public and private clouds.
	Public cloud được xây dựng, kiểm soát và bảo trì bởi nhà cung cấp dịch vụ đám mây bên thứ ba. Với Public cloud, bất kỳ ai muốn mua dịch vụ đám mây đều có thể truy cập và sử dụng tài nguyên. Tính khả dụng chung cho công chúng là một điểm khác biệt chính giữa Public cloud và Private cloud.
# Hybrid cloud
A hybrid cloud is a computing environment that uses both public and private clouds in an inter-connected environment. A hybrid cloud environment can be used to allow a private cloud to surge for increased, temporary demand by deploying public cloud resources. Hybrid cloud can be used to provide an extra layer of security. For example, users can flexibly choose which services to keep in public cloud and which to deploy to their private cloud infrastructure.
	Hybrid cloud là một môi trường điện toán sử dụng cả Public cloud và Private cloud trong một môi trường kết nối với nhau. Môi trường Hybrid cloud có thể được sử dụng để cho phép Private cloud tăng đột biến khi nhu cầu tạm thời tăng lên bằng cách triển khai tài nguyên Public cloud. Điện toán Hybrid cloud có thể được sử dụng để cung cấp thêm một lớp bảo mật. Ví dụ, người dùng có thể linh hoạt lựa chọn dịch vụ nào muốn giữ lại trên Public cloud và dịch vụ nào muốn triển khai trên cơ sở hạ tầng Private cloud của họ.

| **Public cloud**                                                                                                                    | **Private cloud**                                                                                                               | **Hybrid cloud**                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| No capital expenditures to scale up (Không cần chi phí đầu tư vốn để mở rộng quy mô)                                                | Organizations have complete control over resources and security (Các tổ chức có toàn quyền kiểm soát tài nguyên và bảo mật)     | Provides the most flexibility (Cung cấp tính linh hoạt cao nhất)                                                                        |
| Applications can be quickly provisioned and deprovisioned (Ứng dụng có thể được cấp phát và thu hồi nhanh chóng)                    | Data is not collocated with other organizations’s data (Dữ liệu không được đặt chung với dữ liệu của các tổ chức khác)          | Organizations determine where to run their applications (Các tổ chức quyết định nơi chạy ứng dụng của họ)                               |
| Organizations pay only for what they use (Tổ chức chỉ trả tiền cho những gì họ sử dụng)                                             | Hardware must be purchased for startup and maintenance (Phải mua phần cứng để khởi động và bảo trì)                             | Organizations control security, compliance, or legal requirements (Các tổ chức kiểm soát các yêu cầu về bảo mật, tuân thủ hoặc pháp lý) |
| Organizations don’t have complete control over resources and security (Tổ chức không có toàn quyền kiểm soát tài nguyên và bảo mật) | Organizations are responsible for hardware maintenance and updates (Các tổ chức chịu trách nhiệm bảo trì và cập nhật phần cứng) |                                                                                                                                         |
# Multi-cloud
In a multi-cloud scenario, you use multiple public cloud providers. Maybe you use different features from different cloud providers. Or maybe you started your cloud journey with one provider and are in the process of migrating to a different provider. Regardless, in a multi-cloud environment you deal with two (or more) public cloud providers and manage resources and security in both environments.
	Trong kịch bản Multi-cloud, bạn sử dụng nhiều nhà cung cấp dịch vụ đám mây công cộng. Có thể bạn sử dụng các tính năng khác nhau từ các nhà cung cấp đám mây khác nhau. Hoặc có thể bạn bắt đầu hành trình đám mây của mình với một nhà cung cấp và đang trong quá trình chuyển sang một nhà cung cấp khác. Dù sao đi nữa, trong môi trường Multi-cloud, bạn làm việc với hai (hoặc nhiều hơn) nhà cung cấp dịch vụ đám mây công cộng và quản lý tài nguyên và bảo mật trong cả hai môi trường.
# Azure Arc
Azure Arc is a set of technologies that helps manage your cloud environment. Azure Arc can help manage your cloud environment whether it's a public cloud solely on Azure, a private cloud in your datacenter, a hybrid configuration, or even a multi-cloud environment running on multiple cloud providers at once.
	Azure Arc là một tập hợp các công nghệ giúp quản lý môi trường đám mây của bạn. Azure Arc có thể giúp quản lý môi trường đám mây của bạn cho dù đó là Public cloud chỉ trên Azure, private cloud trong trung tâm dữ liệu của bạn, Hybrid configuration hoặc thậm chí là môi trường multi-cloud chạy trên nhiều nhà cung cấp đám mây cùng một lúc.
# Azure VMware Solution
What if you’re already established with VMware in a private cloud environment but want to migrate to a public or hybrid cloud? Azure VMware Solution lets you run your VMware workloads in Azure with seamless integration and scalability.
	Điều gì sẽ xảy ra nếu bạn đã thiết lập VMware trong môi trường đám mây riêng nhưng muốn chuyển sang đám public cloud hoặc hybrid cloud? Azure VMware Solution cho phép bạn chạy khối lượng công việc VMware của mình trong Azure với khả năng tích hợp và mở rộng liền mạch.

## Liên quan
- [[Cloud computing]] — khái niệm cloud
- [[Infrastructure as a service (IaaS)]] — các loại dịch vụ cloud

*Mục "Liên quan" do Claude thêm · 2026-11-30*
