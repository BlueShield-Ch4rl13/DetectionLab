# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-01 05:35 UTC  
**Listas generadas:** 2026-12-02T00:49:46Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 887 | Caza programada, no alerta directa |
| Dominio | 529 | Caza programada, no alerta directa |
| URL | 283 | Caza programada, no alerta directa |
| Hash | 511 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 29 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (74 de 2284)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 74 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 938 |
| IClickFix | 255 |
| malware_download | 100 |
| Vidar | 82 |
| Unknown Stealer | 75 |
| Mirai | 64 |
| ClearFake | 63 |
| Greedyrat Turns Android TV Boxes Into a Money-Printing Cloud Phone Farm & Proxyjacking Empire | 57 |
| WARDENStealer | 53 |
| LostTrust Revival Tied to Eclipse Ransomware Targets US | 28 |
| AMOS | 26 |
| StrelaStealer | 26 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 887 |
| `wazuh/cti_dominio` | 529 |
| `wazuh/cti_url` | 283 |
| `wazuh/cti_hash` | 511 |
| `wazuh/cti_cve_kev` | 29 |
| `splunk/cti_ip.csv` | 887 |
| `splunk/cti_dominio.csv` | 529 |
| `splunk/cti_url.csv` | 283 |
| `splunk/cti_hash.csv` | 511 |
| `splunk/cti_cve_kev.csv` | 29 |
| `sentinel/CTI_Ip.csv` | 887 |
| `sentinel/CTI_Dominio.csv` | 529 |
| `sentinel/CTI_Url.csv` | 283 |
| `sentinel/CTI_Hash.csv` | 511 |
| `elastic/cti_ip.ndjson` | 887 |
| `elastic/cti_dominio.ndjson` | 529 |
| `elastic/cti_url.ndjson` | 283 |
| `elastic/cti_hash.ndjson` | 511 |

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
