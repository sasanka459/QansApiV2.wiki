```mermaid
graph TD
    %% Define Styles
    classDef vnet fill:#f9fafd,stroke:#0078d4,stroke-width:2px,stroke-dasharray: 5 5,color:#0078d4;
    classDef subnet fill:#f2f7fa,stroke:#50e3c2,stroke-width:2px,color:#000;
    classDef resource fill:#fff,stroke:#333,stroke-width:1px;
    classDef public fill:#fff2cc,stroke:#d6b656,stroke-width:1px;
    classDef internet fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px;
    classDef transformation fill:#ffe6cc,stroke:#d79b00,stroke-width:1.5px;

    %% Internet Boundary
    subgraph Internet ["🌐 Public Internet"]
        Target[Destination Server<br>IP: 93.184.216.34]
    end
    class Internet internet;

    %% Cloud Network Boundary
    subgraph VNet ["☁️ Virtual Network (VNet) <br> CIDR: 10.0.0.0/16"]
        
        subgraph Subnet ["📦 Private Subnet <br> CIDR: 10.0.1.0/24"]
            VM["🖥️ Virtual Machine (VM)<br>Private IP: 10.0.1.4"]
        end
        
        NAT["⚡ NAT Gateway"]
        PIP["🔲 Public IP Resource<br>Static IP: 40.85.23.10"]
        
        %% SNAT Box to show transformation
        subgraph SNAT_Process ["⚙️ SNAT IP Transformation"]
            Trans["Source: 10.0.1.4<br>🔄<br>Source: 40.85.23.10"]
        end
        class SNAT_Process transformation;
        
    end
    class VNet vnet;
    class Subnet subnet;
    class VM resource;
    class NAT resource;
    class PIP public;

    %% Data Flow & Transformation Relations
    VM -->|1. Request Sent<br>Src: 10.0.1.4<br>Dst: 93.184.216.34| NAT
    NAT --> Trans
    Trans -->|2. Attaches Public IP| PIP
    PIP -->|3. Route out to Internet| Target

    %% Return Traffic
    Target -.->|4. Response Sent<br>Src: 93.184.216.34<br>Dst: 40.85.23.10| PIP
    PIP -.->|5. Reverse SNAT| Trans
    Trans -.->|6. Original IP Restored| NAT
    NAT -.->|7. Delivered to VM<br>Dst: 10.0.1.4| VM




```