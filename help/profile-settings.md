---
title: Ajustar configuración de perfil
description: Obtenga información sobre cómo configurar la conexión de correo electrónico, la firma y la disponibilidad del calendario en la configuración del perfil de Adobe Marketo Qualifier.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '475'
ht-degree: 2%
---

# Configuración de perfil

En el panel de navegación izquierdo, expanda **[!UICONTROL Configuración]** y seleccione **[!UICONTROL Configuración del perfil]**. Utilice esta configuración para administrar sus datos personales, la conexión de correo electrónico, el calendario y la disponibilidad del chat.

![Página de aterrizaje de configuración de perfil con conexiones de correo electrónico y configuración de firma](assets/profile-settings-default.png){width="800" zoomable="yes"}

## Configuración de correo electrónico

En la pestaña **[!UICONTROL Configuración de correo electrónico]**, configure las conexiones de correo electrónico.

* **[!UICONTROL Conexiones de correo electrónico]**: Select Microsoft Outlook o Google y siga el proceso de inicio de sesión. Consulte [Conectar Outlook](integrations.md#connect-outlook) para obtener acceso que usted apruebe y la ruta de aprobación del administrador, si es necesario.
* **[!UICONTROL Firma de correo electrónico]**: agregue o actualice la firma utilizada en los correos electrónicos generados.

### Contexto de redacción de correo electrónico

![Contexto del correo electrónico](assets/profile-email-instructions.png)

Para establecer el tono, la estructura y el estilo del correo electrónico de forma coherente, abra la pestaña **[!UICONTROL Instrucciones de correo electrónico]** en Configuración del perfil. También puede acceder a la configuración del perfil seleccionando **[!UICONTROL Personalizar el estilo de escritura]** sobre la secuencia de puntos de contacto de un flujo de trabajo saliente.

Escriba su contexto en una marca sin formato en el área de **[!UICONTROL instrucciones de correo electrónico]**.
Utilícelo para definir lo siguiente:

* Tono y voz
* Estructura y longitud
* Personalization y reglas de saludo
* Estilo de línea de asunto
* Uso de las señales de participación
* Cómo se enmarcan las métricas, los puntos de prueba y las historias de los clientes

De forma predeterminada, los borradores utilizan un contexto de estilo house, por lo que los borradores existentes no cambiarán hasta que agregue su propio contexto.

## Configuración del calendario

Al conectar un calendario, se configura la página de reservas personal y el vínculo de reserva en [!DNL Adobe Marketo Qualifier]. Los clientes potenciales ven sus horas de apertura en su propia zona horaria. Marketo Qualifier agrega el vínculo de reserva a los correos electrónicos de asistencia, por lo que no es necesario crear ni pegar una dirección URL de programación.

En la ficha **[!UICONTROL Configuración del calendario]**, conecte el calendario y configure las preferencias de la reunión.

* **[!UICONTROL Conexión del calendario]**—Select **[!UICONTROL Conéctese a Outlook]** o **[!UICONTROL Conéctese a Google]** y siga el proceso de inicio de sesión.
* **[!UICONTROL Correo electrónico de confirmación de la reunión]**: defina el asunto y el cuerpo del mensaje de correo electrónico de confirmación que recibe un posible cliente después de reservar una reunión. Para agregar un vínculo de equipos a la reunión, seleccione **[!UICONTROL Incluir vínculo de reunión de Microsoft Teams]**.
* **[!UICONTROL Preferencias]**: establezca la longitud de reunión predeterminada y el búfer entre reuniones.

Las horas de apertura siguen la configuración de [disponibilidad del calendario](#calendar-availability). Para conocer la experiencia de reserva de clientes potenciales y cómo se registran las reservas, consulte [Reserva de reuniones](outbound-workflows.md#meeting-booking).

Si desconecta el calendario:

* Los vínculos de reserva activos dejan de funcionar.
* La página de reserva muestra un mensaje de no disponibilidad temporal.
* La configuración se conservará cuando vuelva a conectarse.

## Disponibilidad del calendario

La disponibilidad del calendario en Adobe Marketo Qualifier se basa en dos entradas:

* Su calendario conectado de Outlook o Google
* Las reglas de disponibilidad y de franja horaria de **[!UICONTROL Disponibilidad del calendario]**

Marketo Qualifier lee el estado de disponibilidad, no los detalles del evento, del calendario conectado. Combina este estado con las reglas para determinar los espacios de tiempo que los posibles clientes pueden reservar.

Puede configurar lo siguiente:

* Horas laborables por día de la semana
* Varios bloques al día, por ejemplo, de 9:00 a.m. a mediodía y de 1:00 a 5:00 p.m.
* Su huso horario
* Duración de la reunión
* Búfer antes y después de las reuniones
* Aviso mínimo
* Ventana de reserva

>[!MORELIKETHIS]
>
>* [Flujos de trabajo salientes](outbound-workflows.md)
>* [Integraciones](integrations.md)
>* [Tareas](tasks.md)
