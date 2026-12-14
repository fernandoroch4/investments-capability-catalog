# Investments Capability Catalog (GitOps SSOT)

Repositório declarativo de referência do subdomínio de Investimentos Financeiros (estudo de caso em *sandbox* — Dissertação MDETI).

## Estrutura
- `catalog/capabilities-catalog.yaml`: Catálogo central de capacidades alinhado ao **BIAN Service Landscape v12.0** (nível CIM/PIM).
- `manifests/`: Manifestos de arquitetura em nível de aplicação alinhados ao **DDD** (nível PIM/PSM).
- `.github/workflows/cac-gitops-gate.yml`: Pipeline GitOps atuando como *Policy Enforcement Point* (PEP).
