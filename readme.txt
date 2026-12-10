# Delta UPS by SNMP (versão enxuta): template para Zabbix 7.0

Template para nobreaks Delta com placa **Mini SNMP IPv6** (ou SNMP IPv6 / InsightPower), testado na linha **RT Gen2 5/6/8/10 kVA** (ex.: `UPS103R2RT2N035`).

Coleta só o essencial: estado da bateria, valores nominais de tensão e frequência e identificação do equipamento.

- Arquivo: `template_delta_ups_snmp_enxuto.yaml`
- Nome do template no Zabbix: **Delta UPS by SNMP**
- Grupo: `Templates/Power`
- Versão do Zabbix: 7.0 (validado por importação no 7.0.23)

Usa apenas a **UPS-MIB padrão (RFC1628)**, que a placa da Delta implementa, com **OIDs numéricos**. Não é preciso instalar arquivos MIB no Zabbix server/proxy.

## Itens coletados

| Item | OID | Unidade | Intervalo |
|---|---|---|---|
| Bateria: autonomia estimada | 1.3.6.1.2.1.33.1.2.3.0 | s (o agente envia minutos; o template converte ×60) | 1m |
| Bateria: carga | 1.3.6.1.2.1.33.1.2.4.0 | % | 1m |
| Bateria: temperatura | 1.3.6.1.2.1.33.1.2.7.0 | °C | 1m |
| Nominal: tensão de entrada | 1.3.6.1.2.1.33.1.9.1.0 | V | 1h |
| Nominal: frequência de entrada | 1.3.6.1.2.1.33.1.9.2.0 | Hz (o agente envia em 0,1 Hz; o template converte ×0,1) | 1h |
| Nominal: tensão de saída | 1.3.6.1.2.1.33.1.9.3.0 | V | 1h |
| Nominal: frequência de saída | 1.3.6.1.2.1.33.1.9.4.0 | Hz (o agente envia em 0,1 Hz; o template converte ×0,1) | 1h |
| Fabricante | 1.3.6.1.2.1.33.1.1.1.0 | texto, vai para o inventário *Vendor* | 1h |
| Modelo | 1.3.6.1.2.1.33.1.1.2.0 | texto, vai para o inventário *Model* | 1h |
| Firmware do nobreak | 1.3.6.1.2.1.33.1.1.3.0 | texto, vai para o inventário *Software* | 1h |
| Firmware da placa SNMP | 1.3.6.1.2.1.33.1.1.4.0 | texto | 1h |
| Nome do nobreak | 1.3.6.1.2.1.33.1.1.5.0 | texto | 1h |

Os itens nominais e de identificação usam *Discard unchanged with heartbeat (1d)*: só gravam no histórico quando o valor muda, ou uma vez por dia.

## Triggers

| Severidade | Trigger | Condição |
|---|---|---|
| Alta | Carga da bateria criticamente baixa | carga < `{$UPS.BATTERY.CAPACITY.MIN.CRIT}` |
| Média | Carga da bateria baixa | carga < `{$UPS.BATTERY.CAPACITY.MIN.WARN}` (depende da trigger crítica, para não alertar duas vezes) |
| Média | Autonomia estimada baixa | maior autonomia em `{$TIME.PERIOD}` < `{$UPS.BATTERY.RUNTIME.MIN.WARN}` |
| Média | Temperatura da bateria alta | menor temperatura em `{$TIME.PERIOD}` > `{$UPS.BATTERY.TEMP.MAX.WARN}` |

Esta versão **não tem** alerta de "operando em bateria", "bateria esgotada", sobrecarga nem "sem coleta SNMP". A primeira indicação de queda de energia é a carga da bateria cair abaixo de 50%.

## Macros

| Macro | Padrão | Uso |
|---|---|---|
| `{$UPS.BATTERY.CAPACITY.MIN.WARN}` | 50 | carga mínima da bateria (%) para alerta médio |
| `{$UPS.BATTERY.CAPACITY.MIN.CRIT}` | 25 | carga mínima da bateria (%) para alerta alto |
| `{$UPS.BATTERY.RUNTIME.MIN.WARN}` | 600 | autonomia mínima, em segundos |
| `{$UPS.BATTERY.TEMP.MAX.WARN}` | 40 | temperatura máxima da bateria (°C) |
| `{$TIME.PERIOD}` | 5m | janela de tempo das triggers de autonomia e temperatura |

Para mudar um limite em um nobreak só, sobrescreva a macro na aba **Macros** do host.

## Gráfico e dashboard do template

- Gráfico **Delta UPS: Bateria: carga e autonomia**: carga no eixo esquerdo, autonomia no direito.
- Dashboard **Delta UPS: Visão geral**, com esse gráfico. Abra em *Monitoring → Hosts → Dashboards* na linha do host.

## Instalação

1. **Na placa SNMP do nobreak** (interface web): habilite SNMP, cadastre o IP do Zabbix server/proxy em *SNMP Access* e defina uma community com permissão de leitura.
2. **No Zabbix:** *Data collection → Templates → Import* → `template_delta_ups_snmp_enxuto.yaml`.
3. Crie o host com **interface SNMP** (IP da placa, porta 161, **SNMPv2**, community `{$SNMP_COMMUNITY}`) e crie a macro `{$SNMP_COMMUNITY}` no host com a community da placa.
4. Vincule o template **Delta UPS by SNMP**.
5. Opcional: na aba **Inventory** do host, escolha **Automatic** para preencher fabricante, modelo e firmware.

### Atualizando a partir da versão completa

Se a versão completa do template já estiver instalada, importe o arquivo enxuto marcando **Delete missing** em *Items, Triggers, Graphs, Discovery rules, Dashboards* e *Value maps*. Os 12 itens mantidos continuam com o histórico. Os itens removidos são apagados junto com o histórico deles.

## Teste rápido via SNMP

Do servidor/proxy Zabbix:

```bash
# identificação: deve retornar fabricante, modelo e firmware
snmpwalk -v2c -c SUA_COMMUNITY IP_DA_PLACA 1.3.6.1.2.1.33.1.1

# conferência de escala: frequência nominal de saída, esperado ~600 (= 60,0 Hz)
snmpget -v2c -c SUA_COMMUNITY IP_DA_PLACA 1.3.6.1.2.1.33.1.9.4.0
```

Se a frequência vier **já em Hz** (ex.: `60` em vez de `600`), remova o pré-processamento *Custom multiplier* dos dois itens de frequência nominal.

## Diferenças em relação ao template antigo da comunidade (Zabbix 6.0)

- Não depende do arquivo UPS-MIB instalado no servidor: todos os OIDs são numéricos.
- As frequências nominais são convertidas de 0,1 Hz para Hz. O template antigo mostrava os valores sem conversão (600 em vez de 60).
- A autonomia é convertida de minutos para segundos, então o Zabbix exibe em formato legível (ex.: `5.07h`).
- A trigger "carga < 90%" do template antigo, que disparava a cada recarga após uma queda de energia, foi removida. As triggers de carga baixa e crítica agora têm dependência entre si.
- Fabricante, modelo e firmware alimentam o inventário do host.