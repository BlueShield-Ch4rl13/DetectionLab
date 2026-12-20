# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-20 03:23 UTC  
**Listas generadas:** 2026-12-20T11:26:48Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 868 | Caza programada, no alerta directa |
| Dominio | 347 | Caza programada, no alerta directa |
| URL | 354 | Caza programada, no alerta directa |
| Hash | 328 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 49 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (32 de 1929)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 32 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1052 |
| malware_download | 100 |
| Mirai | 78 |
| Unknown Stealer | 74 |
| Coruna | 61 |
| ClearFake | 50 |
| Mozi | 40 |
| magecart | 34 |
| XMRIG | 31 |
| Unknown Loader | 27 |
| Bazuka: The Fraud Framework That Can Do It All | 26 |
| ROMULUS Campaign: CNCMachineRMS RAT Analysis | 26 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 868 |
| `wazuh/cti_dominio` | 347 |
| `wazuh/cti_url` | 354 |
| `wazuh/cti_hash` | 328 |
| `wazuh/cti_cve_kev` | 49 |
| `splunk/cti_ip.csv` | 868 |
| `splunk/cti_dominio.csv` | 347 |
| `splunk/cti_url.csv` | 354 |
| `splunk/cti_hash.csv` | 328 |
| `splunk/cti_cve_kev.csv` | 49 |
| `sentinel/CTI_Ip.csv` | 868 |
| `sentinel/CTI_Dominio.csv` | 347 |
| `sentinel/CTI_Url.csv` | 354 |
| `sentinel/CTI_Hash.csv` | 328 |
| `elastic/cti_ip.ndjson` | 868 |
| `elastic/cti_dominio.ndjson` | 347 |
| `elastic/cti_url.ndjson` | 354 |
| `elastic/cti_hash.ndjson` | 328 |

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
