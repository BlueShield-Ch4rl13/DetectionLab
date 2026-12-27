# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-27 04:07 UTC  
**Listas generadas:** 2026-12-27T12:26:59Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 941 | Caza programada, no alerta directa |
| Dominio | 2435 | Caza programada, no alerta directa |
| URL | 331 | Caza programada, no alerta directa |
| Hash | 492 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 43 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (46 de 4245)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 46 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 3324 |
| malware_download | 100 |
| Unknown Loader | 64 |
| Volant Manticore: Flying Under the Radar | 64 |
| Mirai | 57 |
| magecart | 54 |
| Unknown Stealer | 45 |
| ClearFake | 38 |
| Mozi | 37 |
| Unknown RAT | 36 |
| VShell | 35 |
| AMOS | 27 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 941 |
| `wazuh/cti_dominio` | 2435 |
| `wazuh/cti_url` | 331 |
| `wazuh/cti_hash` | 492 |
| `wazuh/cti_cve_kev` | 43 |
| `splunk/cti_ip.csv` | 941 |
| `splunk/cti_dominio.csv` | 2435 |
| `splunk/cti_url.csv` | 331 |
| `splunk/cti_hash.csv` | 492 |
| `splunk/cti_cve_kev.csv` | 43 |
| `sentinel/CTI_Ip.csv` | 941 |
| `sentinel/CTI_Dominio.csv` | 2435 |
| `sentinel/CTI_Url.csv` | 331 |
| `sentinel/CTI_Hash.csv` | 492 |
| `elastic/cti_ip.ndjson` | 941 |
| `elastic/cti_dominio.ndjson` | 2435 |
| `elastic/cti_url.ndjson` | 331 |
| `elastic/cti_hash.ndjson` | 492 |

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
