# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-14 18:33 UTC  
**Listas generadas:** 2026-12-15T00:04:14Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 930 | Caza programada, no alerta directa |
| Dominio | 239 | Caza programada, no alerta directa |
| URL | 202 | Caza programada, no alerta directa |
| Hash | 1421 | **Alerta directa**: un hash coincide o no |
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

## Que se descarto del feed (38 de 2830)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 38 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1703 |
| ZStealer | 228 |
| Vidar | 120 |
| malware_download | 100 |
| Mirai | 67 |
| AMOS | 59 |
| From Edge Appliances to Fileless Windows Residency: PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework | 54 |
| ClearFake | 34 |
| StrelaStealer | 30 |
| NemesIIS: widespread exploitation within 24 hours of disclosure | 28 |
| Mozi | 25 |
| Gunra Ransomware Group: Victims  Leak Site  TTPs & IOCs | 22 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 930 |
| `wazuh/cti_dominio` | 239 |
| `wazuh/cti_url` | 202 |
| `wazuh/cti_hash` | 1421 |
| `wazuh/cti_cve_kev` | 18 |
| `splunk/cti_ip.csv` | 930 |
| `splunk/cti_dominio.csv` | 239 |
| `splunk/cti_url.csv` | 202 |
| `splunk/cti_hash.csv` | 1421 |
| `splunk/cti_cve_kev.csv` | 18 |
| `sentinel/CTI_Ip.csv` | 930 |
| `sentinel/CTI_Dominio.csv` | 239 |
| `sentinel/CTI_Url.csv` | 202 |
| `sentinel/CTI_Hash.csv` | 1421 |
| `elastic/cti_ip.ndjson` | 930 |
| `elastic/cti_dominio.ndjson` | 239 |
| `elastic/cti_url.ndjson` | 202 |
| `elastic/cti_hash.ndjson` | 1421 |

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
