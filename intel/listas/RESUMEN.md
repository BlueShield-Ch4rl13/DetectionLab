# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-05 05:51 UTC  
**Listas generadas:** 2026-12-05T14:58:36Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 767 | Caza programada, no alerta directa |
| Dominio | 244 | Caza programada, no alerta directa |
| URL | 1660 | Caza programada, no alerta directa |
| Hash | 1290 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 24 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (91 de 4052)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 91 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1047 |
| VShell | 1044 |
| Mirai | 442 |
| SNOWLIGHT | 310 |
| SalatStealer | 202 |
| malware_download | 100 |
| Cobalt Strike | 96 |
| Unknown Loader | 83 |
| Hidden Infostealers in Browser Extensions: A YouTube Campaign Targeting Roblox Players | 78 |
| IClickFix | 46 |
| Unknown Stealer | 45 |
| Unknown RAT | 39 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 767 |
| `wazuh/cti_dominio` | 244 |
| `wazuh/cti_url` | 1660 |
| `wazuh/cti_hash` | 1290 |
| `wazuh/cti_cve_kev` | 24 |
| `splunk/cti_ip.csv` | 767 |
| `splunk/cti_dominio.csv` | 244 |
| `splunk/cti_url.csv` | 1660 |
| `splunk/cti_hash.csv` | 1290 |
| `splunk/cti_cve_kev.csv` | 24 |
| `sentinel/CTI_Ip.csv` | 767 |
| `sentinel/CTI_Dominio.csv` | 244 |
| `sentinel/CTI_Url.csv` | 1660 |
| `sentinel/CTI_Hash.csv` | 1290 |
| `elastic/cti_ip.ndjson` | 767 |
| `elastic/cti_dominio.ndjson` | 244 |
| `elastic/cti_url.ndjson` | 1660 |
| `elastic/cti_hash.ndjson` | 1290 |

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
