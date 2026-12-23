# Servidor web em CentOS Stream 10

Projeto para alojar um site em casa, num servidor com Apache, PHP e MariaDB, instalado, protegido e otimizado com scripts.

**Autores:** João Lourenço e Miguel Lucas. ATEC Palmela, Cibersegurança.

> **Estado:** estrutura criada. Os scripts estão em desenvolvimento.

## Estrutura

```text
├── README.md               este ficheiro
├── .gitignore              o que não vai para o GitHub
├── scripts/
│   ├── web/                Apache e PHP
│   ├── base-de-dados/      MariaDB
│   ├── rede/               IP fixo, firewall e router
│   ├── seguranca/          SELinux, Fail2ban, Mod_security e HTTPS
│   └── manutencao/         backups, atualizações e monitorização
├── site/                   páginas do site
└── capturas/               imagens para o relatório
```

## O que vai em cada pasta

| Pasta | Tema | Para que serve |
|---|---|---|
| `scripts/web/` | Servidor web | Instalar os serviços, publicar o site e otimizar o Apache e o PHP |
| `scripts/base-de-dados/` | Base de dados | Proteger e otimizar o MariaDB |
| `scripts/rede/` | Rede | Definir o IP fixo, a firewall e o acesso pela Internet |
| `scripts/seguranca/` | Segurança | Limitar os acessos, bloquear ataques e ativar o HTTPS |
| `scripts/manutencao/` | Manutenção | Fazer backups, atualizar o sistema e vigiar os logs |
| `site/` | Site | Guardar as páginas que o Apache mostra |
| `capturas/` | Relatório | Guardar as imagens que provam que cada passo funciona |

## Plano dos scripts

A **pasta** diz o tema. O **número** diz a ordem em que se corre.

| Feito | N.º | Pasta | Objetivo |
|:---:|:---:|---|---|
| ☐ | 01 | `web/` | Instalar Apache, PHP e MariaDB e publicar o site |
| ☐ | 02 | `base-de-dados/` | Configuração segura do MariaDB |
| ☐ | 03 | `rede/` | IP fixo e firewall, com as portas 22, 80 e 443 |
| ☐ | 04 | `seguranca/` | SELinux, log central e SSH só com chaves |
| ☐ | 05 | `seguranca/` | Fail2ban, com alertas por email |
| ☐ | 06 | `seguranca/` | Mod_security com as regras OWASP CRS |
| ☐ | 07 | `web/` | Otimização do Apache |
| ☐ | 08 | `base-de-dados/` | Otimização do MariaDB |
| ☐ | 09 | `web/` | Ajustes do PHP |
| ☐ | 10 | `manutencao/` | Backup diário e atualizações |
| ☐ | 11 | `manutencao/` | Hora certa, relatórios e alertas |

Na rede com IP público, depois dos anteriores: abrir as portas no router (`rede/`) e ativar o HTTPS (`seguranca/`).

## Regras de organização

- **Scripts:** número, tema e extensão, sem espaços nem acentos. Exemplo: `03_firewall.sh`.
- **Capturas:** o mesmo número do script. Exemplo: `03_firewall.png`.
- **Passwords e chaves:** nunca se guardam no repositório.
- **Capturas com dados pessoais:** tapar o IP público e os emails antes de enviar.
