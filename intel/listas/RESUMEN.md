# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-13 07:29 UTC  
**Listas generadas:** 2026-12-13T20:42:10Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 627 | Caza programada, no alerta directa |
| Dominio | 122 | Caza programada, no alerta directa |
| URL | 281 | Caza programada, no alerta directa |
| Hash | 876 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 18 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (28 de 1934)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 28 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1079 |
| AMOS | 137 |
| malware_download | 100 |
| Mirai | 79 |
| How AI Revived a Stalled Attack on a U.S. Retailer | 50 |
| Mozi | 45 |
| StrelaStealer | 33 |
| Sliver | 27 |
| Unknown Loader | 26 |
| VShell | 25 |
| NemesIIS Exploitation (CVE-2026-142748) | 24 |
| ClearFake | 20 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 627 |
| `wazuh/cti_dominio` | 122 |
| `wazuh/cti_url` | 281 |
| `wazuh/cti_hash` | 876 |
| `wazuh/cti_cve_kev` | 18 |
| `splunk/cti_ip.csv` | 627 |
| `splunk/cti_dominio.csv` | 122 |
| `splunk/cti_url.csv` | 281 |
| `splunk/cti_hash.csv` | 876 |
| `splunk/cti_cve_kev.csv` | 18 |
| `sentinel/CTI_Ip.csv` | 627 |
| `sentinel/CTI_Dominio.csv` | 122 |
| `sentinel/CTI_Url.csv` | 281 |
| `sentinel/CTI_Hash.csv` | 876 |
| `elastic/cti_ip.ndjson` | 627 |
| `elastic/cti_dominio.ndjson` | 122 |
| `elastic/cti_url.ndjson` | 281 |
| `elastic/cti_hash.ndjson` | 876 |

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
