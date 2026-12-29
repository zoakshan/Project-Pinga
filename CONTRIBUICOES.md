# Project Pinga — BY EXPBPM
## Contribuições e créditos de desenvolvimento — até a versão 1.1.5

**Autoria do projeto, direção técnica e desenvolvimento das adaptações: EXPBPM.** Com auxílio de Codex, Dot do ChatGPT e GPT-OSS.

O Project Pinga nasceu da iniciativa da EXPBPM de ampliar o suporte a diferentes combinações de hardware. As bases existentes apresentavam limitações de compatibilidade e configuração em determinadas máquinas. A EXPBPM conduziu a integração, adaptação, correção, otimização e validação necessárias para reunir esses recursos em uma distribuição própria.

## Contribuições atribuídas à EXPBPM

1. Concepção, identidade, direção técnica e manutenção do Project Pinga.
2. Integração e adaptação das diferentes bases de compatibilidade em um pacote unificado.
3. Adaptação dos caminhos de execução para processadores Sandy Bridge e Ivy Bridge sem AVX2, incluindo tratamento de CPUs sem F16C e seleção automática do núcleo compatível.
4. Integração e aprimoramento do suporte a diferentes GPUs AMD e NVIDIA, incluindo combinações de hardware legado.
5. Tratamento de incompatibilidades, instruções ilegais, inicialização, tela preta e mecanismos de recuperação de falhas. Casos ainda não resolvidos permanecem em investigação.
6. Adaptação e organização do modo Compat, preparação de shaders, avisos de pipeline e painel de diagnóstico.
7. Adaptação e integração do launcher e da interface em português, incluindo F9/F10, perfis, presets e controles agrupados.
8. Integração e ajustes de upscaling e geração de quadros, incluindo MVFG, FSR e XeSS, seus seletores, dependências e avisos de reinício.
9. Implementação e integração das opções experimentais de redução gráfica, do Batata e Batata extremo; ajuste individual e restauração de configurações.
10. Definição do perfil inicial em 720p nativo, com geração de quadros desativada por padrão, e ajustes de densidade de população e tráfego.
11. Adaptação e melhoria do diagnóstico local, relatório de log, cópia manual, registro de eventos técnicos e proteção dos dados pessoais sem telemetria automática.
12. Pesquisa de desempenho, identificação de gargalos de CPU/RAM/VRAM, comparações controladas, testes manuais, validação de candidatos e correção de regressões.
13. Controle de versões, organização do processo de compilação, preservação de versões anteriores e preparação dos pacotes completos, patches e código-fonte.
14. Documentação, suporte à comunidade, coleta de feedback, manutenção do canal oficial e distribuição gratuita aos usuários.

## Registro cumulativo das próximas versões

Cada versão deverá acrescentar as modificações efetivamente conduzidas pela EXPBPM, com descrição da mudança, componente afetado e resultado de validação quando disponível. O registro deve distinguir código novo, adaptação de código existente, integração de dependências e contribuições externas. As entradas anteriores devem ser preservadas.

## Bases e licenças

Os códigos, bibliotecas e contribuições preexistentes permanecem com seus autores e licenças originais, preservados nos respectivos arquivos. Os créditos acima reconhecem o trabalho específico de integração, desenvolvimento e adaptação da EXPBPM no Pinga, não reivindicam a autoria integral de código de terceiros.
