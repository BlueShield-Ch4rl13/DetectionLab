# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-12 17:51 UTC  
**Listas generadas:** 2026-12-12T21:22:41Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 823 | Caza programada, no alerta directa |
| Dominio | 146 | Caza programada, no alerta directa |
| URL | 227 | Caza programada, no alerta directa |
| Hash | 748 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 18 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (27 de 1971)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 27 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1103 |
| AMOS | 127 |
| malware_download | 100 |
| How AI Revived a Stalled Attack on a U.S. Retailer | 50 |
| VShell | 37 |
| ClearFake | 36 |
| Mirai | 35 |
| Unknown Loader | 34 |
| Potassium | 32 |
| Sliver | 29 |
| Mozi | 29 |
| Remcos | 25 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 823 |
| `wazuh/cti_dominio` | 146 |
| `wazuh/cti_url` | 227 |
| `wazuh/cti_hash` | 748 |
| `wazuh/cti_cve_kev` | 18 |
| `splunk/cti_ip.csv` | 823 |
| `splunk/cti_dominio.csv` | 146 |
| `splunk/cti_url.csv` | 227 |
| `splunk/cti_hash.csv` | 748 |
| `splunk/cti_cve_kev.csv` | 18 |
| `sentinel/CTI_Ip.csv` | 823 |
| `sentinel/CTI_Dominio.csv` | 146 |
| `sentinel/CTI_Url.csv` | 227 |
| `sentinel/CTI_Hash.csv` | 748 |
| `elastic/cti_ip.ndjson` | 823 |
| `elastic/cti_dominio.ndjson` | 146 |
| `elastic/cti_url.ndjson` | 227 |
| `elastic/cti_hash.ndjson` | 748 |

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
