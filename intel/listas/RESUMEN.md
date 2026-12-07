# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-07 05:54 UTC  
**Listas generadas:** 2026-12-07T18:01:19Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 930 | Caza programada, no alerta directa |
| Dominio | 1115 | Caza programada, no alerta directa |
| URL | 572 | Caza programada, no alerta directa |
| Hash | 1074 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 24 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (87 de 3778)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 87 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1149 |
| Unknown Loader | 465 |
| GammaLoad | 249 |
| Mozi | 203 |
| Coinminer | 186 |
| StrelaStealer | 142 |
| Amadey | 133 |
| Unknown RAT | 130 |
| Mirai | 129 |
| Unknown Stealer | 101 |
| malware_download | 100 |
| php.shin_webshell | 92 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 930 |
| `wazuh/cti_dominio` | 1115 |
| `wazuh/cti_url` | 572 |
| `wazuh/cti_hash` | 1074 |
| `wazuh/cti_cve_kev` | 24 |
| `splunk/cti_ip.csv` | 930 |
| `splunk/cti_dominio.csv` | 1115 |
| `splunk/cti_url.csv` | 572 |
| `splunk/cti_hash.csv` | 1074 |
| `splunk/cti_cve_kev.csv` | 24 |
| `sentinel/CTI_Ip.csv` | 930 |
| `sentinel/CTI_Dominio.csv` | 1115 |
| `sentinel/CTI_Url.csv` | 572 |
| `sentinel/CTI_Hash.csv` | 1074 |
| `elastic/cti_ip.ndjson` | 930 |
| `elastic/cti_dominio.ndjson` | 1115 |
| `elastic/cti_url.ndjson` | 572 |
| `elastic/cti_hash.ndjson` | 1074 |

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
