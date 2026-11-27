Wazuh + Zabbix + Grafana | Filtros de Rede e Segurança Web

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%20%26%20XDR-00a9e5?style=flat-square&logo=wazuh&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-Monitoring-d40000?style=flat-square&logo=zabbix&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-f46800?style=flat-square&logo=grafana&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

Repositório prático voltado para **segurança de redes, monitoramento de aplicações web e correlação de eventos**. O objetivo é reunir regras customizadas para o **Wazuh**, scripts de integração com o **Zabbix** e dashboards para o **Grafana**, validados em ambiente de laboratório antes da aplicação em produção.

---

Objetivo do Projeto

Ambientes web expostos geram alto volume de ruído nos logs. Este projeto foca em:
* Filtrar tentativas reais de reconhecimento e exploração em aplicações baseadas em **WordPress, Swagger (OpenAPI) e PHP**.
* Correlacionar anomalias de camada HTTP e de rede para reduzir falsos positivos.
* Integrar alertas críticos do SIEM (Wazuh) com métricas de disponibilidade e tráfego (Zabbix) em painéis unificados (Grafana).

---

Estrutura do Repositório

```text
.
├── wazuh/
│   └── rules/
│       ├── 100200-web_network_filters.xml     # Filtros gerais OWASP, scanners e rajadas 4xx/5xx
│       └── 100300-wp_swagger_php_filters.xml  # Regras focadas em WordPress, Swagger e PHP
├── scripts/                                   # Scripts Python/Bash de ponte Wazuh -> Zabbix (em breve)
├── zabbix/                                    # Templates e itens Zabbix Trapper (em breve)
├── grafana/                                   # Dashboards exportados em JSON (em breve)
├── tests/
│   └── sample_web_logs.txt                    # Amostras de logs para validacao via wazuh-logtest
└── docs/                                      # Diagramas de arquitetura e evidencias de testes
```

---

Módulos e Roadmap

| Módulo | Tecnologia | Descrição | Status |
| :--- | :--- | :--- | :---: |
| **Filtros Web Gerais** | Wazuh (XML) | Detecção de SQLi, XSS, Path Traversal, arquivos sensíveis e scanners (Nikto, SQLMap, Gobuster). | 🚧 Em teste no lab |
| **Filtros de Stack Web** | Wazuh (XML) | Regras dedicadas para WordPress (`wp-login`, `xmlrpc`, webshells), Swagger/OpenAPI e PHP (LFI/RCE). | 🚧 Em teste no lab |
| **Filtros de Rede** | Wazuh (XML) | Detecção de Port Scan, bloqueios de firewall e força bruta SSH. | 📋 Planejado |
| **Conector SIEM → NMS** | Python + Zabbix | Envio automatizado de alertas de alta severidade (`high_severity_zabbix`) via `zabbix_sender`. | 📋 Planejado |
| **Dashboards Unificados** | Grafana (JSON) | Painéis correlacionando alertas de segurança (Wazuh Indexer) e métricas de rede (Zabbix). | 📋 Planejado |

---

Como Validar as Regras (Wazuh Manager)

Antes de reiniciar o serviço em ambiente de testes, valide sempre a sintaxe e o disparo das regras usando o `wazuh-logtest`:

1. Copie os arquivos XML para `/var/ossec/etc/rules/` e ajuste as permissões:
   ```bash
   sudo chown wazuh:wazuh /var/ossec/etc/rules/100*.xml
   sudo chmod 660 /var/ossec/etc/rules/100*.xml
   ```

2. Execute o testador de logs offline:
   ```bash
   sudo /var/ossec/bin/wazuh-logtest
   ```

3. Insira as linhas de exemplo disponíveis em `tests/sample_web_logs.txt` e confirme o disparo dos IDs esperados (`100200–100322`).

4. Reinicie o gerenciador após confirmar ausência de erros:
   ```bash
   sudo systemctl restart wazuh-manager
   ```

---

Aviso de Uso

Todas as regras, logs de exemplo e simulações documentadas neste repositório são executados exclusivamente em servidores de laboratório autorizados, sem exposição de dados sensíveis ou endereços reais de produção.

---

Autor

**Daniel Jesus Morais**
* GitHub: [@DanJesusTI](https://github.com/DanJesusTI)
