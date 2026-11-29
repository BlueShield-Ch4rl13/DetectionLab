# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-11-29 11:33 UTC  
**Listas generadas:** 2026-11-29T14:50:36Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 491 | Caza programada, no alerta directa |
| Dominio | 286 | Caza programada, no alerta directa |
| URL | 227 | Caza programada, no alerta directa |
| Hash | 1510 | **Alerta directa**: un hash coincide o no |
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

## Que se descarto del feed (132 de 2646)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 132 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1586 |
| ZStealer | 141 |
| ClearFake | 119 |
| malware_download | 100 |
| WARDENStealer | 70 |
| Mirai | 58 |
| Unknown Loader | 47 |
| AMOS | 38 |
| Remcos | 35 |
| Unknown Stealer | 24 |
| Adversary Unmasked APT Profile - Star Blizzard | 23 |
| WannaCryptor | 21 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 491 |
| `wazuh/cti_dominio` | 286 |
| `wazuh/cti_url` | 227 |
| `wazuh/cti_hash` | 1510 |
| `wazuh/cti_cve_kev` | 27 |
| `splunk/cti_ip.csv` | 491 |
| `splunk/cti_dominio.csv` | 286 |
| `splunk/cti_url.csv` | 227 |
| `splunk/cti_hash.csv` | 1510 |
| `splunk/cti_cve_kev.csv` | 27 |
| `sentinel/CTI_Ip.csv` | 491 |
| `sentinel/CTI_Dominio.csv` | 286 |
| `sentinel/CTI_Url.csv` | 227 |
| `sentinel/CTI_Hash.csv` | 1510 |
| `elastic/cti_ip.ndjson` | 491 |
| `elastic/cti_dominio.ndjson` | 286 |
| `elastic/cti_url.ndjson` | 227 |
| `elastic/cti_hash.ndjson` | 1510 |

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
