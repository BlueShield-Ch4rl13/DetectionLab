# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-04 04:05 UTC  
**Listas generadas:** 2026-12-04T06:39:42Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 811 | Caza programada, no alerta directa |
| Dominio | 201 | Caza programada, no alerta directa |
| URL | 442 | Caza programada, no alerta directa |
| Hash | 906 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 25 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (9 de 2369)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 9 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1097 |
| Risk Alert: Widespread Propagation of the FlyLegit Botnet | 177 |
| Mirai | 133 |
| VShell | 108 |
| Unknown Stealer | 100 |
| malware_download | 99 |
| Unknown Loader | 74 |
| Vidar | 62 |
| Unknown RAT | 51 |
| Remcos | 30 |
| SNOWLIGHT | 29 |
| Mozi | 25 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 811 |
| `wazuh/cti_dominio` | 201 |
| `wazuh/cti_url` | 442 |
| `wazuh/cti_hash` | 906 |
| `wazuh/cti_cve_kev` | 25 |
| `splunk/cti_ip.csv` | 811 |
| `splunk/cti_dominio.csv` | 201 |
| `splunk/cti_url.csv` | 442 |
| `splunk/cti_hash.csv` | 906 |
| `splunk/cti_cve_kev.csv` | 25 |
| `sentinel/CTI_Ip.csv` | 811 |
| `sentinel/CTI_Dominio.csv` | 201 |
| `sentinel/CTI_Url.csv` | 442 |
| `sentinel/CTI_Hash.csv` | 906 |
| `elastic/cti_ip.ndjson` | 811 |
| `elastic/cti_dominio.ndjson` | 201 |
| `elastic/cti_url.ndjson` | 442 |
| `elastic/cti_hash.ndjson` | 906 |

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
