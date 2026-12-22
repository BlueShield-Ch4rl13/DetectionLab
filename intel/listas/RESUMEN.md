# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-22 09:58 UTC  
**Listas generadas:** 2026-12-22T13:16:19Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 879 | Caza programada, no alerta directa |
| Dominio | 366 | Caza programada, no alerta directa |
| URL | 378 | Caza programada, no alerta directa |
| Hash | 288 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 48 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (66 de 1977)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 66 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1000 |
| IClickFix | 211 |
| malware_download | 98 |
| Unknown Stealer | 90 |
| Unknown Loader | 54 |
| ClearFake | 51 |
| Vidar | 46 |
| New Lindnor Backdoor and Glut of Security Killers Used in Ransomware Attack on U.S. Org | 39 |
| Mirai | 37 |
| Bundestrojaner | 31 |
| SideWinder | 24 |
| AMOS | 22 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 879 |
| `wazuh/cti_dominio` | 366 |
| `wazuh/cti_url` | 378 |
| `wazuh/cti_hash` | 288 |
| `wazuh/cti_cve_kev` | 48 |
| `splunk/cti_ip.csv` | 879 |
| `splunk/cti_dominio.csv` | 366 |
| `splunk/cti_url.csv` | 378 |
| `splunk/cti_hash.csv` | 288 |
| `splunk/cti_cve_kev.csv` | 48 |
| `sentinel/CTI_Ip.csv` | 879 |
| `sentinel/CTI_Dominio.csv` | 366 |
| `sentinel/CTI_Url.csv` | 378 |
| `sentinel/CTI_Hash.csv` | 288 |
| `elastic/cti_ip.ndjson` | 879 |
| `elastic/cti_dominio.ndjson` | 366 |
| `elastic/cti_url.ndjson` | 378 |
| `elastic/cti_hash.ndjson` | 288 |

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
