# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-17 09:22 UTC  
**Listas generadas:** 2026-12-17T12:10:44Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 1144 | Caza programada, no alerta directa |
| Dominio | 261 | Caza programada, no alerta directa |
| URL | 443 | Caza programada, no alerta directa |
| Hash | 253 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 40 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (70 de 2171)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 70 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1144 |
| Remus | 139 |
| Mirai | 107 |
| malware_download | 99 |
| QUIC and Covert: Novel HTTP/3-Powered RATs Target Southeast Asian Governments | 78 |
| ClearFake | 58 |
| Vidar | 42 |
| Mozi | 38 |
| Sliver | 36 |
| Unknown Stealer | 34 |
| IClickFix | 26 |
| VShell | 25 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 1144 |
| `wazuh/cti_dominio` | 261 |
| `wazuh/cti_url` | 443 |
| `wazuh/cti_hash` | 253 |
| `wazuh/cti_cve_kev` | 40 |
| `splunk/cti_ip.csv` | 1144 |
| `splunk/cti_dominio.csv` | 261 |
| `splunk/cti_url.csv` | 443 |
| `splunk/cti_hash.csv` | 253 |
| `splunk/cti_cve_kev.csv` | 40 |
| `sentinel/CTI_Ip.csv` | 1144 |
| `sentinel/CTI_Dominio.csv` | 261 |
| `sentinel/CTI_Url.csv` | 443 |
| `sentinel/CTI_Hash.csv` | 253 |
| `elastic/cti_ip.ndjson` | 1144 |
| `elastic/cti_dominio.ndjson` | 261 |
| `elastic/cti_url.ndjson` | 443 |
| `elastic/cti_hash.ndjson` | 253 |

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
