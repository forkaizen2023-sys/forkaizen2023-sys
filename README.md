# David Jaimes Olivo

AppSec, CI supply chain, and cloud identity (OIDC). Agents that share a job with workload identity.

Alicante, Spain · [nexusdigital.pro](https://nexusdigital.pro) · [LinkedIn](https://www.linkedin.com/in/david-jaimes-olivo-6b4255108) · david@nexusdigital.pro

## Read this first

The profile is the index. These four repos are the argument.

| Repo | What it is | What it is not |
| --- | --- | --- |
| [session-ranker](https://github.com/forkaizen2023-sys/session-ranker) | Lab that ranks unusual sessions under an analyst budget *k*. Compares Isolation Forest, MAD, a rate residual, and Mahalanobis. The claim can lose. | Not a SIEM, not an APT detector, not a 99% false-positive claim. |
| [agent-oidc-coupling](https://github.com/forkaizen2023-sys/agent-oidc-coupling) | Operator threat model: untrusted text → agent with tools → same job as `GITHUB_TOKEN`, OIDC, or a cloud role. | Not a CVE list. The failure is privilege continuity, not the prompt. |
| [mcp-secure-context-demo](https://github.com/forkaizen2023-sys/mcp-secure-context-demo) | Minimal MCP server: one tool, validated input, high-level output. Includes what happens if validation is skipped. | Not a production gateway. |
| [gitcare](https://github.com/forkaizen2023-sys/gitcare) | Local SAST for VS Code. Code stays on the machine. | Not a cloud scanner. |

## How I scope the work

- Narrow tools. Validated input. No secret in the agent.
- A number only counts if the method can fail in public.
- Clinic systems and security research use the same rule: least privilege, readable code, a log of what left the box.

## En castellano

[Nexus Digital](https://nexusdigital.pro) automatiza un proceso de clínica (citas, recordatorios, seguimiento) con Python donde hace falta determinismo e IA donde el texto no cabe en una regla. Secretos fuera del agente. No es un caso de paciente publicado.

Contacto: david@nexusdigital.pro
