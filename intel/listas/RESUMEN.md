# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-18 03:47 UTC  
**Listas generadas:** 2026-12-18T11:50:15Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 1453 | Caza programada, no alerta directa |
| Dominio | 1245 | Caza programada, no alerta directa |
| URL | 899 | Caza programada, no alerta directa |
| Hash | 786 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 42 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (136 de 4519)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 136 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1736 |
| Cobalt Strike | 510 |
| IClickFix | 505 |
| AsyncRAT | 501 |
| DarkComet | 162 |
| malware_download | 100 |
| Mirai | 98 |
| ClearFake | 66 |
| GhostWaves and GHOSTBLADE: How Coruna and DarkSword Evolved into Multi-Chain iOS Delivery Hubs | 64 |
| Vidar | 59 |
| Unknown RAT | 49 |
| Unknown Loader | 48 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 1453 |
| `wazuh/cti_dominio` | 1245 |
| `wazuh/cti_url` | 899 |
| `wazuh/cti_hash` | 786 |
| `wazuh/cti_cve_kev` | 42 |
| `splunk/cti_ip.csv` | 1453 |
| `splunk/cti_dominio.csv` | 1245 |
| `splunk/cti_url.csv` | 899 |
| `splunk/cti_hash.csv` | 786 |
| `splunk/cti_cve_kev.csv` | 42 |
| `sentinel/CTI_Ip.csv` | 1453 |
| `sentinel/CTI_Dominio.csv` | 1245 |
| `sentinel/CTI_Url.csv` | 899 |
| `sentinel/CTI_Hash.csv` | 786 |
| `elastic/cti_ip.ndjson` | 1453 |
| `elastic/cti_dominio.ndjson` | 1245 |
| `elastic/cti_url.ndjson` | 899 |
| `elastic/cti_hash.ndjson` | 786 |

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
