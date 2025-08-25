---
label: Comprobando la integridad de tu ISO
icon: hash-24
layout: default
order: 23
---

# Comprobando la integridad de tu ISO
--------------------------------

En el equipo de ArkanoidOS nos tomamos muy en serio la seguridad, integridad y autenticidad de cada una de las ISOs de ArkanoidOS, y conocemos que en medio de tu proceso de descarga de las mismas, pueden ocurrir un par de... deslices (como descargas erróneas, o posiblemente una ISO plagiada); así que... te proveemos aquí las claves de verificación SHA256 de cada una de las ISO disponibles, y cuando la tengas lista, verifiques su autenticidad, integridad y seguridad.

¡Empieza tu aventura por ArkanoidOS con el pie derecho!

## PROCEDIMIENTO PARA VERIFICAR LA AUTENTICIDAD, INTEGRIDAD Y SEGURIDAD DE LAS ISOs

Para verificar la autenticidad, seguridad e integridad de la ISO que descargaste, sigue los siguientes pasos:

1. En primer lugar, debes tener a la mano la ISO que quieres analizar.

2. Una vez la tengas, abre una ventana de Windows PowerShell como Administrador.

3. Una vez en la ventana de PowerShell, ejecuta el siguiente comando, puntualizando la ruta donde descargaste la ISO que quieres analizar:

`Get-FileHash <ruta a la ISO> -Algorithm SHA256.`

!!!
Un ejemplo de ello sería: `Get-FileHash "C:\Users\Admin\Downloads\W10P ROS Go v2023.02.01 Rev02 (Actualización) Final.iso" -Algorithm SHA256.`
!!!

!!!success
Si el código que obtienes **ES IGUAL** que el que aparece aquí en la KB: Significa que la ISO que descargaste es segura, auténtica e íntegra, y es segura para usarse. Si obtuviste este resultado, ¡procede sin problemas a instalar ArkanoidOS!.
!!!

!!!danger
Si el código que te otorga PowerShell **ES DIFERENTE** que el que aparece aquí en la KB: Significa que la ISO que descargaste **NO ES SEGURA DE USAR**, pudo haber sido falsificada o directamente **TIENE ERRORES**, y no deberías usarla, ya que podrías enfrentarte a problemas en la instalación o si la instalas, puedes infectarte con virus o algo por el estilo.

Te recomendamos, en este caso, que vuelvas a descargar la ISO desde el servicio correspondiente, y te asegures de que cuentas con buena conexión a Internet y en la medida de lo posible, trates de evitar los aceleradores de descargas, ya que si la conexión llega a dropearse inesperadamente, la ISO puede volver a corromperse.
!!!

Dicho esto, ¡aquí están las claves SHA256 de nuestras ISO!

==- ArkanoidOS 10 Lite v2022.01.00 Rev01 "Glaciar Rising"

**CLAVE SHA256:**

01F62B8F08D3D5D062D0363FD23180234F18EFCDF96B802D4F2D8128BF6CEC19c
===

==- ArkanoidOS 10 Lite v2023.02.01 Rev02 "The Reforged Protocol"

**Clave SHA256:**

D1EE55975C233ABFAD4C6077F56D0DE97E3161AD208BCDB0A97CE8527DC60A9
===

==- ArkanoidOS 10 + (Plus) v2023.01.00 Rev01 "Temasek Phantom 22H2"

**Clave SHA256:**

D29F8EC9E56A025253ABF8C55BB6E9A7E84247A06A4EEAAB8EB32C198DCDDFED
===

==- ArkanoidOS 11 + (Plus) v2023.02.00 Rev01 "Esland Valley RC1"

**Clave SHA256:**

5F5A60A30D05EC545C53C5C618A19AB9E3550476223EAC5A4E7BC8EAE1ABBD2B
===

==- ArkanoidOS 11 Lite v2023.11.00 Rev01 "San Francisco Mavericks"

**Clave SHA256:**

D56467B8ABC094F39AA120DF5402E3E034EFEE94A2C5FDE38B2C9464DB193A
===

==- ArkanoidOS 10 Pro (Enterprise LTSC 2019) v2023.12.00 Rev01 "Storm Phoenix"

**Clave SHA256:**

C14C3ED06E0E1C0245C703B26C3162B9CB3BB7E6A469C8A4B730E41D9BF4F3C3
===

==- ArkanoidOS 10 Pro (Enterprise LTSC 2021) v2024.01.00 Rev01 "Kinetic Eagle"

**Clave SHA256:**

389D8BDF04B21EC5A04DEEDF5B2AFD26271B0FB2932027EBECBC1332C9A860
===

==- ArkanoidOS 8.1 Lite v2024.02.00 Rev01 "Titan Legends Reboot"

**Clave SHA256:**

D9596556ABF9BEEBDE5190C3F0A4837C8B71500C7B7817AD9D74D422C7C8C6EA
===

==- ArkanoidOS 8.1 + (Plus) v2024.03.00 Rev01 "Blendtwisted Parallels"

**Clave SHA256:**

67BA37553550A6FE8D9CE60F1C9619B548A8AAB8F1EC003DDEC3696341F67C6
===

==- ArkanoidOS 7 Lite v2024.04.00 Rev01 "Starlight Moonflowers"

**Clave SHA256:**

6AE3DA09231DFAB679643DCC10F9A64A0FA1BAD0886F0059D720DA279F5890B5
===

==- ArkanoidOS 8.1 Pro v2024.05.00 Rev01 "Protocol 526: Uprised Heroes Legacy"

**Clave SHA256:**

70313DF9EC06E94DF5A78E4A6A2048289AC1ADB24FA7E856F2775B51E8FC5FBF
===

==- ArkanoidOS 7 + (Plus) v2024.06.00 Rev01 "Tokyo Samurai"

**Clave SHA256:**

7098D838468417A46341AA5E88D0F8578137DC7BA61BE630505971F31B9325FA
===

==- ArkanoidOS 7 Pro v2024.07.00 Rev01 "Turbo Knockout" FINAL NEW RELEASE

**Clave SHA256:**

15F5276AD8232D5C3C90B04B5CE69AB81C8C3F83BB472AA8506FF4DEE50B9
===
