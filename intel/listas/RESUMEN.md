# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-11-28 11:28 UTC  
**Listas generadas:** 2026-11-28T14:50:53Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 858 | Caza programada, no alerta directa |
| Dominio | 166 | Caza programada, no alerta directa |
| URL | 177 | Caza programada, no alerta directa |
| Hash | 407 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 27 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (51 de 1659)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 51 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 848 |
| ZStealer | 135 |
| malware_download | 100 |
| Mirai | 64 |
| ClearFake | 47 |
| Unknown Loader | 40 |
| VShell | 30 |
| Vidar | 29 |
| Cobalt Strike | 28 |
| Adversary Unmasked APT Profile - Star Blizzard | 23 |
| IClickFix | 22 |
| PureRAT | 20 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 858 |
| `wazuh/cti_dominio` | 166 |
| `wazuh/cti_url` | 177 |
| `wazuh/cti_hash` | 407 |
| `wazuh/cti_cve_kev` | 27 |
| `splunk/cti_ip.csv` | 858 |
| `splunk/cti_dominio.csv` | 166 |
| `splunk/cti_url.csv` | 177 |
| `splunk/cti_hash.csv` | 407 |
| `splunk/cti_cve_kev.csv` | 27 |
| `sentinel/CTI_Ip.csv` | 858 |
| `sentinel/CTI_Dominio.csv` | 166 |
| `sentinel/CTI_Url.csv` | 177 |
| `sentinel/CTI_Hash.csv` | 407 |
| `elastic/cti_ip.ndjson` | 858 |
| `elastic/cti_dominio.ndjson` | 166 |
| `elastic/cti_url.ndjson` | 177 |
| `elastic/cti_hash.ndjson` | 407 |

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
