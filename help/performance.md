---
title: Rendimiento de salida en Adobe Marketo Qualifier
description: Obtenga información sobre cómo revisar los informes Rendimiento de la organización y Rendimiento de la campaña en Adobe Marketo Qualifier para rastrear la actividad y los resultados salientes.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/ofBw7JHKkkQaPOeUZ6rreLDAhAfineLveBeVYK-CerQ'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: 9c53860b-cccc-5459-8aaa-1ce63e824212
    internal-label: Reporting
subfeature_v2:
  - id: 273c6647-b67a-5ded-864b-43b39292aeeb
    internal-label: Outbound performance
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '633'
ht-degree: 0%
---

# Rendimiento de salida en Adobe Marketo Qualifier

Para hacer un seguimiento de la actividad y los resultados salientes en tu equipo, selecciona **[!UICONTROL Rendimiento de salida]** en el panel de navegación izquierdo. El tablero tiene dos vistas: **[!UICONTROL Rendimiento de la organización]** y **[!UICONTROL Rendimiento de la campaña]**.

![Página de aterrizaje de rendimiento saliente que muestra la ficha Información general filtrada a los resultados del usuario actual](assets/outbound-performance-default.png){width="800" zoomable="yes"}

## Filtro y período de tiempo

Estos controles se aplican a todas las vistas y pestañas:

* **[!UICONTROL Filtros]**: Para reducir el tablero por miembro del equipo y campaña, seleccione **[!UICONTROL Filtros]**.
* **[!UICONTROL Período de tiempo]**: Select tiene una ventana de informes de 7, 15, 30, 60, 90, 180 o 365 días.

La pestaña **[!UICONTROL Rendimiento de la organización]** > **[!UICONTROL Información general]** se abre con sus propios resultados, y tiene **[!UICONTROL Filtrar por miembro del equipo]** establecido en usted. Este valor predeterminado se aplica a todos los usuarios, incluidos los administradores. Para ver los resultados de toda la organización, abra el filtro de miembros del equipo y seleccione **[!UICONTROL Borrar todo]**.

## Rendimiento de organización

**[!UICONTROL Rendimiento de la organización]** informa sobre la actividad saliente y los resultados en todo el equipo. Tiene tres fichas: **[!UICONTROL Información general]**, **[!UICONTROL Correos electrónicos]** y **[!UICONTROL Tareas]**.

### Pestaña Información general

La pestaña **[!UICONTROL Información general]** resume los resultados salientes. Haga clic en cualquiera de los cuadros para mostrar el gráfico con esa información.

Todos los mosaicos y el gráfico de **[!UICONTROL Tendencia del rendimiento]** siguen el filtro de miembros del equipo y el período de tiempo seleccionado. Para el mismo filtro y período, **[!UICONTROL los posibles clientes activos]** y **[!UICONTROL las reuniones reservadas]** coinciden con la [pestaña Información general de la página Flujos de trabajo salientes](outbound-workflows.md#review-the-outbound-workflows-overview). Las reuniones reservadas cuentan las reservas realizadas durante el período seleccionado.

Para ver los posibles clientes activos y las reuniones reservadas juntos, seleccione **[!UICONTROL Canalización]**.

![Información general con la canalización seleccionada, que muestra los posibles clientes activos, las reuniones reservadas y la tendencia del rendimiento](assets/outbound-performance-overview-pipeline.png){width="800" zoomable="yes"}

* **Mosaicos**: Canalización, participación por correo electrónico y actividad manual, cada uno con un cambio de tendencia con respecto al período anterior.
* **Gráfico de tendencias de rendimiento**: Rendimiento saliente durante el período de tiempo seleccionado.
* Tabla **[!UICONTROL Actividad del equipo]**: Actividad clasificada por representante.
* **Prospectos totales**: El número total de prospectos, no solo los activos, por lo que el volumen saliente total no se subestima.

### Pestaña Correos electrónicos

La pestaña **[!UICONTROL Correos electrónicos]** informa sobre el volumen y la eficacia del correo electrónico:

* **Mosaicos**: tasa de apertura y tasa de clics, mostradas de forma predeterminada para que el rendimiento sea comparable entre campañas de distinto volumen. Para ver los recuentos sin procesar de correos electrónicos enviados, abiertos, pulsados y respondidos, seleccione la opción.
* **Gráfico de tendencias de correo electrónico semanal**: Actividad de correo electrónico por semana.
* Tabla de rendimiento de correo electrónico por representante. Busque en la tabla a un miembro del equipo para encontrar sus resultados de correo electrónico sin desplazarse por la lista completa.

Marketo Qualifier asigna estados independientes a las respuestas y devoluciones fuera de la oficina para que pueda distinguirlas de la participación del cliente potencial.

### Pestaña Tareas

La ficha **[!UICONTROL Tareas]** informa sobre la divulgación manual:

* **Mosaicos**: llamada de teléfono y finalización de mensaje de LinkedIn, incluida la tasa de finalización.
* **Gráfico de tendencias de tareas**: finalización de la tarea durante el período de tiempo seleccionado.
* Tabla de tareas por representante.

## Rendimiento de campaña

**[!UICONTROL Rendimiento de la campaña]** informa sobre los resultados salientes por campaña de flujo de trabajo saliente:

* **Mosaicos KPI**: clientes potenciales activos, tasa de apertura, tasa de clics, tasa de respuesta y reuniones reservadas. El sistema muestra la tasa de apertura y clics de forma predeterminada, de modo que el rendimiento sea comparable entre campañas de distintos volúmenes. Para ver los recuentos sin procesar, seleccione la opción.
* **Gráfico de tendencias de métricas de campaña**: KPI de campaña durante el período de tiempo seleccionado.
* Tabla **[!UICONTROL Campañas]**: correo electrónico, reunión, llamada y actividad de mensaje de LinkedIn para cada campaña. Para ordenar todas las campañas en orden ascendente o descendente, seleccione cualquier encabezado de columna. La ordenación abarca todas las campañas, no solo las que se están viendo en ese momento. Para ver los detalles de nivel representativo de una campaña, expanda su fila. Las filas representativas expandidas permanecen agrupadas en su campaña al ordenar.

## Reuniones planificadas

**[!UICONTROL Reuniones reservadas]** cuenta las reservas hechas en las páginas de reservas personales de los representantes, incluidas las reservas realizadas a través de vínculos reenviados. Cada reserva está vinculada al flujo de trabajo saliente y al representante detrás de ella. Si un posible cliente reenvía el correo electrónico de un representante y un compañero reserva a través del enlace, la reserva se cuenta para ese representante.

Consulte [Reserva de reuniones](outbound-workflows.md#meeting-booking) para conocer la experiencia de reserva y la lista de reuniones reservadas.

>[!MORELIKETHIS]
>
>* [Flujos de trabajo salientes](outbound-workflows.md)
>* [Tareas](tasks.md)
