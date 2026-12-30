# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-30 04:45 UTC  
**Listas generadas:** 2026-12-30T13:29:19Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 569 | Caza programada, no alerta directa |
| Dominio | 589 | Caza programada, no alerta directa |
| URL | 385 | Caza programada, no alerta directa |
| Hash | 507 | **Alerta directa**: un hash coincide o no |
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

## Que se descarto del feed (117 de 2167)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 117 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 950 |
| Mozi | 129 |
| malware_download | 100 |
| Unknown Stealer | 91 |
| Vidar | 55 |
| Mirai | 53 |
| ClearFake | 53 |
| Unknown Loader | 50 |
| SNOWLIGHT | 49 |
| Cobalt Strike | 34 |
| SoWaT | 33 |
| AMOS | 29 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 569 |
| `wazuh/cti_dominio` | 589 |
| `wazuh/cti_url` | 385 |
| `wazuh/cti_hash` | 507 |
| `wazuh/cti_cve_kev` | 48 |
| `splunk/cti_ip.csv` | 569 |
| `splunk/cti_dominio.csv` | 589 |
| `splunk/cti_url.csv` | 385 |
| `splunk/cti_hash.csv` | 507 |
| `splunk/cti_cve_kev.csv` | 48 |
| `sentinel/CTI_Ip.csv` | 569 |
| `sentinel/CTI_Dominio.csv` | 589 |
| `sentinel/CTI_Url.csv` | 385 |
| `sentinel/CTI_Hash.csv` | 507 |
| `elastic/cti_ip.ndjson` | 569 |
| `elastic/cti_dominio.ndjson` | 589 |
| `elastic/cti_url.ndjson` | 385 |
| `elastic/cti_hash.ndjson` | 507 |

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
