# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-08 07:10 UTC  
**Listas generadas:** 2026-12-08T17:29:43Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 1929 | Caza programada, no alerta directa |
| Dominio | 569 | Caza programada, no alerta directa |
| URL | 305 | Caza programada, no alerta directa |
| Hash | 685 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 23 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (39 de 3527)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 38 |
| tipo no usado | 1 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 2329 |
| GammaLoad | 249 |
| StrelaStealer | 137 |
| malware_download | 100 |
| VShell | 72 |
| Mirai | 49 |
| Vidar | 48 |
| AMOS | 47 |
| Unknown Stealer | 42 |
| ClearFake | 38 |
| Unknown Loader | 37 |
| Mozi | 32 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 1929 |
| `wazuh/cti_dominio` | 569 |
| `wazuh/cti_url` | 305 |
| `wazuh/cti_hash` | 685 |
| `wazuh/cti_cve_kev` | 23 |
| `splunk/cti_ip.csv` | 1929 |
| `splunk/cti_dominio.csv` | 569 |
| `splunk/cti_url.csv` | 305 |
| `splunk/cti_hash.csv` | 685 |
| `splunk/cti_cve_kev.csv` | 23 |
| `sentinel/CTI_Ip.csv` | 1929 |
| `sentinel/CTI_Dominio.csv` | 569 |
| `sentinel/CTI_Url.csv` | 305 |
| `sentinel/CTI_Hash.csv` | 685 |
| `elastic/cti_ip.ndjson` | 1929 |
| `elastic/cti_dominio.ndjson` | 569 |
| `elastic/cti_url.ndjson` | 305 |
| `elastic/cti_hash.ndjson` | 685 |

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
