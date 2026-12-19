# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-19 03:43 UTC  
**Listas generadas:** 2026-12-19T11:17:53Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 1337 | Caza programada, no alerta directa |
| Dominio | 246 | Caza programada, no alerta directa |
| URL | 423 | Caza programada, no alerta directa |
| Hash | 281 | **Alerta directa**: un hash coincide o no |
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

## Que se descarto del feed (34 de 2321)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 34 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1279 |
| Mirai | 121 |
| malware_download | 100 |
| Unknown Loader | 78 |
| ClearFake | 66 |
| Vidar | 54 |
| Ghost RAT | 51 |
| XMRIG | 50 |
| Mozi | 43 |
| VShell | 38 |
| Quasar RAT | 36 |
| Bazuka: The Fraud Framework That Can Do It All | 26 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 1337 |
| `wazuh/cti_dominio` | 246 |
| `wazuh/cti_url` | 423 |
| `wazuh/cti_hash` | 281 |
| `wazuh/cti_cve_kev` | 49 |
| `splunk/cti_ip.csv` | 1337 |
| `splunk/cti_dominio.csv` | 246 |
| `splunk/cti_url.csv` | 423 |
| `splunk/cti_hash.csv` | 281 |
| `splunk/cti_cve_kev.csv` | 49 |
| `sentinel/CTI_Ip.csv` | 1337 |
| `sentinel/CTI_Dominio.csv` | 246 |
| `sentinel/CTI_Url.csv` | 423 |
| `sentinel/CTI_Hash.csv` | 281 |
| `elastic/cti_ip.ndjson` | 1337 |
| `elastic/cti_dominio.ndjson` | 246 |
| `elastic/cti_url.ndjson` | 423 |
| `elastic/cti_hash.ndjson` | 281 |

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
