You can take the advantage from NekoImageGallery in serval ways, including:

- Use as a standalone image gallery with search feature
```mermaid
flowchart TD
    A[NekoImageGallery.App] --> B(NekoImageGallery Server)
    A3[Other frontend Apps...] --> B(NekoImageGallery Server)
    subgraph "Server"
    B -->|metadata Storage| C[("Qdrant")]
    B --> |File Storage|D(Local Disks / S3 / MinIO Bucket)
    end
```

- Integrate with your own program as an "image search" engine
```mermaid
flowchart TD
  A[Your Frontend App] --> B(Your backend App)
  subgraph "Server"
  B -.->|Storage your business Data| C1[("Any Database")]
  B -.->|Storage your assets| C2(["Any File Storage Methods"])
  B -->|Sync with your application\nProcess image search queries| D("NekoImageGallery Server")
  D -->|metadata Storage| E[("Qdrant")]
  end
```

- And more...