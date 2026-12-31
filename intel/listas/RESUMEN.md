# Listas de inteligencia

<!-- Generado por tools/sync_cti.py desde ScriptNewsCTI - no editar a mano -->

**Origen:** [ScriptNewsCTI](https://github.com/BlueShield-Ch4rl13/ScriptNewsCTI)  
**Feed generado:** 2026-12-31 10:15 UTC  
**Listas generadas:** 2026-12-31T13:44:07Z  
**Filtro aplicado:** nivel minimo `media`, maximo `30` dias de antiguedad

## Que hay en cada lista

| Indicador | Entradas | Uso previsto |
|---|---:|---|
| IP | 684 | Caza programada, no alerta directa |
| Dominio | 210 | Caza programada, no alerta directa |
| URL | 359 | Caza programada, no alerta directa |
| Hash | 609 | **Alerta directa**: un hash coincide o no |
| CVE en KEV | 34 | Priorizacion de parcheo y caza de explotacion |

## Por que las IP y los dominios no alertan

Un indicador de reputacion coincide muchas veces por motivos aburridos:
sinkholes de investigadores, CDN compartidas, dominios reciclados, rangos
de proveedores de nube. Desplegarlos como alerta directa llena la cola de
eventos que se cierran sin accion, y eso entrena al turno a cerrar sin
mirar. Se despliegan como **consultas de caza programadas con umbral**, en
`deploy/<siem>/consultas/`.

El hash es distinto: no comparte infraestructura con nada legitimo, asi que
va como alerta y ademas sin caducidad.

## Que se descarto del feed (83 de 1945)

| Motivo | Descartados |
|---|---:|
| nivel bajo | 83 |

## Familias mas presentes

| Amenaza | Indicadores |
|---|---:|
| Unknown malware | 990 |
| Mozi | 118 |
| malware_download | 99 |
| SoWaT | 78 |
| ClearFake | 54 |
| Mirai | 53 |
| Greedyrat Turns Android TV Boxes Into a Money-Printing Cloud Phone Farm & Proxyjacking Empire | 45 |
| Vidar | 42 |
| Unknown Stealer | 23 |
| ClearFake Ninety Minutes of Silence  Then a Hidden Browser | 23 |
| AMOS | 22 |
| iPhone Stealer Hides Its Server List in Nike and Facebook Logos | 21 |

## Ficheros generados

| Fichero | Entradas |
|---|---:|
| `wazuh/cti_ip` | 684 |
| `wazuh/cti_dominio` | 210 |
| `wazuh/cti_url` | 359 |
| `wazuh/cti_hash` | 609 |
| `wazuh/cti_cve_kev` | 34 |
| `splunk/cti_ip.csv` | 684 |
| `splunk/cti_dominio.csv` | 210 |
| `splunk/cti_url.csv` | 359 |
| `splunk/cti_hash.csv` | 609 |
| `splunk/cti_cve_kev.csv` | 34 |
| `sentinel/CTI_Ip.csv` | 684 |
| `sentinel/CTI_Dominio.csv` | 210 |
| `sentinel/CTI_Url.csv` | 359 |
| `sentinel/CTI_Hash.csv` | 609 |
| `elastic/cti_ip.ndjson` | 684 |
| `elastic/cti_dominio.ndjson` | 210 |
| `elastic/cti_url.ndjson` | 359 |
| `elastic/cti_hash.ndjson` | 609 |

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
