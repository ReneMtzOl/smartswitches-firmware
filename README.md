# smartswitches-firmware

Imágenes **firmadas** del firmware del coordinador Zigbee SmartSwitches, para actualización OTA.

- La placa descarga `coordinator_s3.bin` de este repositorio por HTTPS (`raw.githubusercontent.com`).
- Solo instala una imagen firmada con la llave del propietario (RSA-3072, verificada en el propio ESP32-S3) y con
  versión mayor que la instalada. Un archivo sin firma válida se rechaza, venga de donde venga.
- El binario no contiene secretos: la red WiFi, la red Zigbee y el emparejamiento con asistentes viven cifrados en
  la placa, no en la imagen.
- `version.json` describe la versión publicada.

El código fuente vive en un repositorio privado aparte. No subas aquí llaves ni archivos sin firmar.
