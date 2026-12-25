# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-25 09:58 UTC  
**Listas generadas:** 2026-12-25T12:53:55Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 757 | Caza programada, no alerta directa |
| Dominio | 229 | Caza programada, no alerta directa |
| URL | 386 | Caza programada, no alerta directa |
| Hash | 397 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 44 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (90 de 1859)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 90 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 853 |
| malware_download | 100 |
| Phorpiex | 74 |
| Unknown Loader | 71 |
| Volant Manticore: Flying Under the Radar | 71 |
| ClearFake | 61 |
| Mozi | 60 |
| Mirai | 52 |
| AMOS | 49 |
| Vidar | 49 |
| Unknown RAT | 45 |
| Unknown Stealer | 38 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 757 |
| `wazuh/cti_dominio` | 229 |
| `wazuh/cti_url` | 386 |
| `wazuh/cti_hash` | 397 |
| `wazuh/cti_cve_kev` | 44 |
| `splunk/cti_ip.csv` | 757 |
| `splunk/cti_dominio.csv` | 229 |
| `splunk/cti_url.csv` | 386 |
| `splunk/cti_hash.csv` | 397 |
| `splunk/cti_cve_kev.csv` | 44 |
| `sentinel/CTI_Ip.csv` | 757 |
| `sentinel/CTI_Dominio.csv` | 229 |
| `sentinel/CTI_Url.csv` | 386 |
| `sentinel/CTI_Hash.csv` | 397 |
| `elastic/cti_ip.ndjson` | 757 |
| `elastic/cti_dominio.ndjson` | 229 |
| `elastic/cti_url.ndjson` | 386 |
| `elastic/cti_hash.ndjson` | 397 |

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
