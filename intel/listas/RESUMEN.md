# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-10 13:39 UTC  
**Listas generadas:** 2026-12-10T21:43:07Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 1322 | Caza programada, no alerta directa |
| Dominio | 129 | Caza programada, no alerta directa |
| URL | 194 | Caza programada, no alerta directa |
| Hash | 865 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 16 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (54 de 2564)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 54 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1696 |
| Mirai | 108 |
| malware_download | 99 |
| Vidar | 69 |
| ClearFake | 43 |
| SalatStealer | 36 |
| NjRAT | 35 |
| One Breach  Two Victims: Emperador Ransomware Group Pivots to Sister Company | 30 |
| WARDENStealer | 26 |
| Malicious bee-js npm Release and Swarm Desktop Releases Deliver SleepyDuck Ethereum C2 Backdoor | 24 |
| QuartzLine's Update Checker Routine Hides a Multi-Stage Persistence Campaign | 22 |
| Remcos | 21 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 1322 |
| `wazuh/cti_dominio` | 129 |
| `wazuh/cti_url` | 194 |
| `wazuh/cti_hash` | 865 |
| `wazuh/cti_cve_kev` | 16 |
| `splunk/cti_ip.csv` | 1322 |
| `splunk/cti_dominio.csv` | 129 |
| `splunk/cti_url.csv` | 194 |
| `splunk/cti_hash.csv` | 865 |
| `splunk/cti_cve_kev.csv` | 16 |
| `sentinel/CTI_Ip.csv` | 1322 |
| `sentinel/CTI_Dominio.csv` | 129 |
| `sentinel/CTI_Url.csv` | 194 |
| `sentinel/CTI_Hash.csv` | 865 |
| `elastic/cti_ip.ndjson` | 1322 |
| `elastic/cti_dominio.ndjson` | 129 |
| `elastic/cti_url.ndjson` | 194 |
| `elastic/cti_hash.ndjson` | 865 |

## Como se instala cada una

Ver `deploy/<siem>/INSTALAR.md`. En resumen:

```bash
# Wazuh: copiar SIN la extension, declarar en ossec.conf y reiniciar
for f in intel/listas/wazuh/*.cdb; do
  sudo install -o root -g wazuh -m 660 "$f" "/var/ossec/etc/lists/$(basename "$f" .cdb)"
done
sudo systemctl restart wazuh-manager

# Splunk: como lookups de la app
cp intel/listas/splunk/*.csv $SPLUNK_HOME/etc/apps/TA-detection-lab/lookups/

# Sentinel: Watchlists > New > importar el CSV, alias sin el prefijo CTI_
# Elastic: bulk al indice de indicadores
curl -XPOST 'localhost:9200/logs-ti_newscti-default/_bulk' \
     -H 'Content-Type: application/x-ndjson' \
     --data-binary @intel/listas/elastic/cti_ip.ndjson
```
