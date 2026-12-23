# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-23 09:40 UTC  
**Listas generadas:** 2026-12-23T12:56:16Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 1215 | Caza programada, no alerta directa |
| Dominio | 172 | Caza programada, no alerta directa |
| URL | 277 | Caza programada, no alerta directa |
| Hash | 373 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 50 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (152 de 2189)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 152 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1233 |
| ZStealer | 210 |
| malware_download | 100 |
| ValleyRAT | 56 |
| Vidar | 49 |
| ClearFake | 36 |
| Unknown Stealer | 34 |
| Unknown Loader | 28 |
| AMOS | 25 |
| Mirai | 23 |
| Unknown RAT | 18 |
| CryRaster: A Four-Stage npm Attack That Drops a Windows RAT | 18 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 1215 |
| `wazuh/cti_dominio` | 172 |
| `wazuh/cti_url` | 277 |
| `wazuh/cti_hash` | 373 |
| `wazuh/cti_cve_kev` | 50 |
| `splunk/cti_ip.csv` | 1215 |
| `splunk/cti_dominio.csv` | 172 |
| `splunk/cti_url.csv` | 277 |
| `splunk/cti_hash.csv` | 373 |
| `splunk/cti_cve_kev.csv` | 50 |
| `sentinel/CTI_Ip.csv` | 1215 |
| `sentinel/CTI_Dominio.csv` | 172 |
| `sentinel/CTI_Url.csv` | 277 |
| `sentinel/CTI_Hash.csv` | 373 |
| `elastic/cti_ip.ndjson` | 1215 |
| `elastic/cti_dominio.ndjson` | 172 |
| `elastic/cti_url.ndjson` | 277 |
| `elastic/cti_hash.ndjson` | 373 |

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
