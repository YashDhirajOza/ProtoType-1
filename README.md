# Smart city architecture for AI agents on Google Cloud

A city project is easier to discuss when you can see it. This page shows how data could travel from a sensor on a street light to a decision on a screen, in eight layers.

**[Read the architecture](https://yashdhirajoza.github.io/ProtoType-1/)**

| Layer | Google Cloud service |
|---|---|
| Collect data from sensors and cameras | Pub/Sub, Cloud Storage |
| Move messages | Pub/Sub |
| Clean and join the stream | Dataflow |
| Store recent and old data | Cloud Storage, BigQuery |
| Train and run models | Vertex AI |
| Let agents work together | Agentspace |
| Security and monitoring | Across all layers |
| Show it to people | Dashboards |

[`Doc.txt`](Doc.txt) explains each layer in simple words: what it does and why it is needed.

It is a design from July 2025 and not a running system. The figures on the page are goals. Later that month our city prototype won the Breakthrough Concept Award at Google Cloud Agentic AI Day. [Read about it](https://yash-oza.vercel.app/projects/svatantra-nagari/).

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
