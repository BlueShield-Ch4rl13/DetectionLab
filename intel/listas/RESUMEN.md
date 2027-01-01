# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2027-01-01 10:46 UTC  
**Listas generadas:** 2027-01-01T14:17:20Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 582 | Caza programada, no alerta directa |
| Dominio | 317 | Caza programada, no alerta directa |
| URL | 529 | Caza programada, no alerta directa |
| Hash | 624 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 32 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (56 de 2108)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 56 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 854 |
| Mozi | 208 |
| Mirai | 115 |
| malware_download | 94 |
| NjRAT | 61 |
| Unknown Loader | 53 |
| WARDENStealer | 53 |
| Vidar | 52 |
| ClearFake | 51 |
| Amadey | 44 |
| Coruna | 40 |
| Raven Stealer | 36 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 582 |
| `wazuh/cti_dominio` | 317 |
| `wazuh/cti_url` | 529 |
| `wazuh/cti_hash` | 624 |
| `wazuh/cti_cve_kev` | 32 |
| `splunk/cti_ip.csv` | 582 |
| `splunk/cti_dominio.csv` | 317 |
| `splunk/cti_url.csv` | 529 |
| `splunk/cti_hash.csv` | 624 |
| `splunk/cti_cve_kev.csv` | 32 |
| `sentinel/CTI_Ip.csv` | 582 |
| `sentinel/CTI_Dominio.csv` | 317 |
| `sentinel/CTI_Url.csv` | 529 |
| `sentinel/CTI_Hash.csv` | 624 |
| `elastic/cti_ip.ndjson` | 582 |
| `elastic/cti_dominio.ndjson` | 317 |
| `elastic/cti_url.ndjson` | 529 |
| `elastic/cti_hash.ndjson` | 624 |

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
