# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-15 15:25 UTC  
**Listas generadas:** 2026-12-16T01:47:00Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 728 | Caza programada, no alerta directa |
| Dominio | 368 | Caza programada, no alerta directa |
| URL | 295 | Caza programada, no alerta directa |
| Hash | 712 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 16 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (103 de 2206)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 101 |
| tipo no usado | 2 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 1034 |
| ZStealer | 228 |
| malware_download | 100 |
| Mirai | 98 |
| ClearFake | 86 |
| Vidar | 58 |
| AMOS | 52 |
| NemesIIS Exploited in the Wild - CVE-2026-142748 | 46 |
| Mozi | 31 |
| Unknown Loader | 25 |
| Bashlite | 21 |
| Agentic offensive framework used in software supply chain attack affecting hundreds | 21 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 728 |
| `wazuh/cti_dominio` | 368 |
| `wazuh/cti_url` | 295 |
| `wazuh/cti_hash` | 712 |
| `wazuh/cti_cve_kev` | 16 |
| `splunk/cti_ip.csv` | 728 |
| `splunk/cti_dominio.csv` | 368 |
| `splunk/cti_url.csv` | 295 |
| `splunk/cti_hash.csv` | 712 |
| `splunk/cti_cve_kev.csv` | 16 |
| `sentinel/CTI_Ip.csv` | 728 |
| `sentinel/CTI_Dominio.csv` | 368 |
| `sentinel/CTI_Url.csv` | 295 |
| `sentinel/CTI_Hash.csv` | 712 |
| `elastic/cti_ip.ndjson` | 728 |
| `elastic/cti_dominio.ndjson` | 368 |
| `elastic/cti_url.ndjson` | 295 |
| `elastic/cti_hash.ndjson` | 712 |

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
