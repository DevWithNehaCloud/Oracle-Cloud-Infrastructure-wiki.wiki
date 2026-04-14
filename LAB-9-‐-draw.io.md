What is draw.io?
draw.io (now officially diagrams.net) is a free, professional-grade diagramming tool used by Cloud Architects to design and visualize cloud infrastructure. For OCI projects, it is the primary tool for creating VCN (Virtual Cloud Network) layouts.

Why use draw.io for OCI Documentation?
Official OCI Icon Set: Includes native icons for all Oracle Cloud services (Compute, Storage, Networking).

Zero Cost: Completely free and open-source.

GitHub Integration: You can save files directly to your GitHub repo, making it perfect for maintaining your project wiki.

Vector Quality: Supports SVG exports, which stay sharp at any zoom level.

Setting up OCI Icons (Quick Steps)
By default, OCI shapes are not visible. To enable them:

Open [app.diagrams.net](https://app.diagrams.net/).

Click "+ More Shapes" in the bottom-left corner.

Scroll to the Networking section and check "Oracle Cloud Infrastructure".

Click Apply. You will now see the OCI icon library in the sidebar.What is draw.io?
draw.io (now officially diagrams.net) is a free, professional-grade diagramming tool used by Cloud Architects to design and visualize cloud infrastructure. For OCI projects, it is the primary tool for creating VCN (Virtual Cloud Network) layouts.

Why use draw.io for OCI Documentation?
Official OCI Icon Set: Includes native icons for all Oracle Cloud services (Compute, Storage, Networking).

Zero Cost: Completely free and open-source.

GitHub Integration: You can save files directly to your GitHub repo, making it perfect for maintaining your project wiki.

Vector Quality: Supports SVG exports, which stay sharp at any zoom level.

Setting up OCI Icons (Quick Steps)
By default, OCI shapes are not visible. To enable them:

Open [app.diagrams.net](https://app.diagrams.net/).

Click "+ More Shapes" in the bottom-left corner.

Scroll to the Networking section and check "Oracle Cloud Infrastructure".

Click Apply. You will now see the OCI icon library in the sidebar.

## 🛠️ Infrastructure Design (draw.io)

I use **draw.io** to document the architecture of my OCI labs. Visualizing the cloud setup helps in understanding the security boundaries and network flow between resources.

### **Standard Architecture Components**
When creating OCI diagrams, I ensure the following are clearly represented:
- **Region & Availability Domains:** The physical scope of the deployment.
- **VCN & Subnets:** Using color-coded boxes to distinguish between Public and Private subnets.
- **Connectivity:** Clearly showing the **Internet Gateway (IGW)**, **NAT Gateway**, and **Service Gateway**.
- **Security:** Placing **Security Lists** or **NSGs** at the subnet or instance level.

### **Export & Maintenance**
- **Format:** I save diagrams as `.svg` files to ensure they are editable and high-resolution.
- **Repository:** Diagrams are stored in the `/images` folder of this repository for easy access within this wiki.

> **Pro-Tip:** Always label your CIDR blocks (e.g., `10.0.0.0/16`) inside the VCN box to keep the documentation technically accurate.