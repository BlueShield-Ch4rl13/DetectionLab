# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2027-01-02 10:01 UTC  
**Listas generadas:** 2027-01-02T12:51:45Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 515 | Caza programada, no alerta directa |
| Dominio | 388 | Caza programada, no alerta directa |
| URL | 680 | Caza programada, no alerta directa |
| Hash | 772 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 22 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (47 de 2402)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 47 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1094 |
| Coruna | 147 |
| Vidar | 142 |
| Mozi | 135 |
| Mirai | 129 |
| Fake GTA VI Malware Exposes MoggyDay Hub | 95 |
| malware_download | 79 |
| Unknown Loader | 64 |
| ClearFake | 48 |
| Sliver | 38 |
| Unknown RAT | 36 |
| NjRAT | 34 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 515 |
| `wazuh/cti_dominio` | 388 |
| `wazuh/cti_url` | 680 |
| `wazuh/cti_hash` | 772 |
| `wazuh/cti_cve_kev` | 22 |
| `splunk/cti_ip.csv` | 515 |
| `splunk/cti_dominio.csv` | 388 |
| `splunk/cti_url.csv` | 680 |
| `splunk/cti_hash.csv` | 772 |
| `splunk/cti_cve_kev.csv` | 22 |
| `sentinel/CTI_Ip.csv` | 515 |
| `sentinel/CTI_Dominio.csv` | 388 |
| `sentinel/CTI_Url.csv` | 680 |
| `sentinel/CTI_Hash.csv` | 772 |
| `elastic/cti_ip.ndjson` | 515 |
| `elastic/cti_dominio.ndjson` | 388 |
| `elastic/cti_url.ndjson` | 680 |
| `elastic/cti_hash.ndjson` | 772 |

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
