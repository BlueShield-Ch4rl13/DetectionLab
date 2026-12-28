# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-28 10:55 UTC  
**Listas generadas:** 2026-12-28T15:16:09Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 507 | Caza programada, no alerta directa |
| Dominio | 350 | Caza programada, no alerta directa |
| URL | 446 | Caza programada, no alerta directa |
| Hash | 570 | **Alerta directa**: un hash coincide o no |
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

## Que se descarto del feed (78 de 1951)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 78 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 916 |
| Mirai | 179 |
| malware_download | 100 |
| Vidar | 99 |
| Unknown Loader | 92 |
| Unknown RAT | 64 |
| Mozi | 59 |
| ClearFake | 51 |
| IClickFix | 34 |
| Remcos | 28 |
| AMOS | 27 |
| UAC-0184: Goodbye Remcos  Hello ZR Agent | 25 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 507 |
| `wazuh/cti_dominio` | 350 |
| `wazuh/cti_url` | 446 |
| `wazuh/cti_hash` | 570 |
| `wazuh/cti_cve_kev` | 43 |
| `splunk/cti_ip.csv` | 507 |
| `splunk/cti_dominio.csv` | 350 |
| `splunk/cti_url.csv` | 446 |
| `splunk/cti_hash.csv` | 570 |
| `splunk/cti_cve_kev.csv` | 43 |
| `sentinel/CTI_Ip.csv` | 507 |
| `sentinel/CTI_Dominio.csv` | 350 |
| `sentinel/CTI_Url.csv` | 446 |
| `sentinel/CTI_Hash.csv` | 570 |
| `elastic/cti_ip.ndjson` | 507 |
| `elastic/cti_dominio.ndjson` | 350 |
| `elastic/cti_url.ndjson` | 446 |
| `elastic/cti_hash.ndjson` | 570 |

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
