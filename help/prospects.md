---
title: Clientes potenciales en [!DNL Adobe Marketo Qualifier]
description: Obtenga información sobre cómo crear su lista de clientes potenciales desde CRM, fuentes importadas y agregadas manualmente, filtrar clientes potenciales y revisar los detalles del cliente potencial en [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/zf2H5rq1JlIT26LqLPMrm2Mq3tSIrLOiTEw6BXb1w2U'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da87d43a-78d4-4b1e-bb4a-743cbd343472
    internal-label: Prospects
subfeature_v2:
  - id: 6aa13f53-6e49-5228-b98a-64c9ebe5af74
    internal-label: Contacts
  - id: 4143255e-1853-5eb6-a189-dece7126669f
    internal-label: Leads
  - id: 78e1f6f5-7122-5e4d-81c3-d3a90e954414
    internal-label: People lists
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 2185b47c53a2382dc2e6baa8bf62bb3118c4410a
workflow-type: tm+mt
source-wordcount: '1339'
ht-degree: 0%
---

# Clientes potenciales

Para ver los posibles clientes y contactos a los que puede acceder, seleccione **[!UICONTROL Clientes potenciales]** en el panel de navegación izquierdo. Utilice la lista para revisar el estado y la actividad más reciente de cada posible cliente.

Los campos de CRM que se vinculan a registros como Propietario, Creado por, Campaña o Cuenta principal muestran el nombre del registro vinculado.

![Tabla de clientes potenciales que muestra el estado del posible cliente y la última actividad para la administración de clientes potenciales](./assets/prospects.png){width="800" zoomable="yes"}

* **[!UICONTROL Posibles clientes]** posibles clientes se le han asignado en el CRM conectado, incluidos los detalles de cada contacto vinculado del posible cliente cuando esté disponible.
* **[!UICONTROL Contactos]** Contactos asignados a usted en el CRM conectado, incluida su cuenta asociada. Los datos de contacto también incluyen el nombre del propietario. Estos detalles están disponibles para Salesforce y Microsoft Dynamics 365.
* **[!UICONTROL Aspectos destacados del marketing]**: clientes potenciales enviados desde Marketo Engage déclencheur o campañas inteligentes por lotes, incluyendo participación como aperturas de correo electrónico o clics.
* **[!UICONTROL Lista de personas]** clientes potenciales que se importan o agregan manualmente.

## Mostrar detalles de contacto en la lista de posibles clientes

La lista **[!UICONTROL posibles clientes]** puede mostrar detalles del contacto vinculado de cada posible cliente junto a los campos de posible cliente. Estos detalles incluyen el nombre del contacto, el correo electrónico, el cargo, el teléfono, el propietario, las fechas de creación y actualización y los campos que el administrador ha asignado.

1. En la lista **[!UICONTROL Posibles clientes]**, abra **[!UICONTROL Ver configuración]**.
1. Muestre y reordene las columnas de contacto que necesite.
1. Para teñir las columnas de contactos de modo que sean fáciles de distinguir de las columnas de posibles clientes, seleccione **[!UICONTROL Resaltar columnas de Contactos]**.

Las columnas de contactos que comparten un nombre con una columna de posible cliente están etiquetadas con su origen, como **[!UICONTROL Puesto (contacto)]**.

Los detalles de contacto vinculados están disponibles para Salesforce y Microsoft Dynamics 365. En Salesforce, los detalles de contacto están disponibles para los posibles clientes que se han convertido en un contacto.

## Revisar el contexto del cliente potencial y exportar la lista

La lista de clientes potenciales resume si hay un contexto adicional disponible para una divulgación personalizada. Un resumen encima de la lista muestra el número de clientes potenciales en cada estado y la columna de contexto muestra el estado de cada cliente potencial:

* **[!UICONTROL Aplicado]** El contexto disponible se aplicó al cliente potencial.
* **[!UICONTROL Parcial]**: solo se aplicó parte del contexto disponible.
* **[!UICONTROL Falta]** No hay contexto adicional disponible.

Para descargar la lista de clientes potenciales actual como archivo CSV, seleccione **[!UICONTROL Exportar CSV]**.

## Crear su lista de clientes potenciales

La lista de clientes potenciales combina personas de más de una fuente:

* **clientes potenciales de CRM**—[!DNL Adobe Marketo Qualifier] importan automáticamente los posibles clientes y contactos asignados al usuario conectado. Consulte [Integraciones](integrations.md).
* **Clientes potenciales importados**: clientes potenciales importados desde un archivo CSV.
* **Perspectivas agregadas manualmente**: Perspectivas individuales agregadas en Marketo Qualifier.

Para agregar clientes potenciales que no provienen de su CRM:

1. En la página **[!UICONTROL Posibles clientes]**, seleccione **[!UICONTROL Lista de personas]**.

   ![Lista de personas](assets/prospects-people-list.png){width="800" zoomable="yes"}

1. Seleccione **[!UICONTROL + Agregar personas]**, luego seleccione **[!UICONTROL Importar CSV]** o **[!UICONTROL Agregar persona]**.

   * Para una importación de CSV, cargue un CSV en formato `firstname,email`.
     El nombre y el correo electrónico son obligatorios. El apellido es opcional. La plantilla CSV no incluye la columna ID de posible cliente de CRM, pero puede agregar la columna y sus valores al archivo antes de la importación. Si la importación falla, revise el mensaje de error de los campos o valores para corregirlos y, a continuación, cargue el archivo de nuevo.
     Asigne campos CSV personalizados o adicionales, no solo los estándar. Marketo Qualifier guarda estos valores en cada posible cliente y los pone a disposición más adelante, incluso para la [generación de correo electrónico](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
   * Para añadir a una persona manualmente, introduzca sus detalles en el formulario.

1. Seleccione **[!UICONTROL Guardar]**.

## Filtrado y búsqueda de clientes potenciales

Para reducir la lista, seleccione **[!UICONTROL Filtro]**. Puede filtrar por:

* Estado de flujo de trabajo saliente
* Creado por
* Cargo
* Cuenta
* Origen
* Última actualización

En las listas **[!UICONTROL Posibles clientes]** y **[!UICONTROL Contactos]**, los filtros de texto como **[!UICONTROL Título del trabajo]** y **[!UICONTROL Correo electrónico]** aceptan hasta cinco valores con el operador contains. Escriba un valor y pulse Intro y, a continuación, añada el siguiente valor. Los resultados incluyen perspectivas que coinciden con cualquiera de los valores. Por ejemplo, un filtro de título de trabajo que contenga `manager` y `director` devuelve los posibles clientes cuyo título contenga alguna de las palabras. Este filtro está disponible para Salesforce y Microsoft Dynamics 365, y se pueden usar los mismos filtros en [Segmentación de flujo de trabajo saliente](outbound-workflows.md#step-2-configure-targeting-filters).

Los administradores también pueden hacer que los campos CRM asignados estén disponibles como filtros. En **[!UICONTROL Configuración de administración]**, active **[!UICONTROL Filtrable]** para cada campo que los usuarios usen para encontrar clientes potenciales. Ver [Asignar campos CRM](integrations.md#map-crm-fields-inbound-mapping).

Los campos admitidos incluyen campos que se vinculan a otro registro CRM y campos numéricos. Filtre los campos vinculados por el nombre del registro, por ejemplo **[!UICONTROL Campaign]** contiene `Webinar` o **[!UICONTROL Creado por]** es `Jane`. Utilice campos numéricos, como **[!UICONTROL No. de Empleados]**, para reducir los posibles clientes por tamaño de compañía u otros recuentos. Combine estas condiciones con otros filtros CRM o utilícelos en [Segmentación de flujo de trabajo saliente](outbound-workflows.md#step-2-configure-targeting-filters).

En la lista **[!UICONTROL Posibles clientes]**, puede filtrar por campos del contacto y la cuenta vinculados de un posible cliente y combinarlos con filtros de posibles clientes. El administrador elige qué campos de contacto y cuenta se pueden filtrar, utilizando las mismas asignaciones de campo que la lista **[!UICONTROL Contactos]**.

En **[!UICONTROL Mis contactos de oportunidad]**, también puede filtrar contactos por campos de sus oportunidades asociadas, como escenario, tipo y fecha de cierre. Los campos de oportunidad tienen etiquetas como **[!UICONTROL Stage (Opportunity)]**, que los distingue de los campos de contacto. El administrador controla qué campos de oportunidad están disponibles como filtros.

También puede filtrar contactos por campos desde su cuenta asociada, como sector, región o tipo de cuenta. El administrador elige qué campos de cuenta se pueden filtrar. Combine filtros de cuenta, contacto y oportunidad para buscar, por ejemplo, contactos con una función específica en cuentas de un sector específico. El filtrado de campos de cuenta está disponible para Salesforce y Microsoft Dynamics 365, y se pueden usar los mismos campos en [Segmentación de flujos de trabajo salientes](outbound-workflows.md#step-2-configure-targeting-filters).

Los campos de cuenta pueden incluir registros vinculados, como **[!UICONTROL Creado por]** de la cuenta. El filtrado de contactos por los registros vinculados de su cuenta está disponible en las vistas **[!UICONTROL Todos]**, **[!UICONTROL Mis contactos]** y **[!UICONTROL Mis contactos de oportunidad]**.

### Filtrar por aspectos destacados de marketing

Revise y dé prioridad a los posibles clientes enviados desde [!DNL Marketo Engage], incluida la actividad de correo electrónico, las visitas web y los rellenos de formulario. Las campañas de déclencheur envían participación a medida que se produce y las campañas por lotes envían posibles clientes aptos cada vez que se ejecutan.

Para filtrar posibles clientes por Aspectos destacados de marketing:

1. Seleccione **[!UICONTROL Filtro]**.
1. Agregue un filtro de Elementos destacados de marketing y establezca el tipo de actividad, la campaña u otros atributos para que se centren en la participación que importa.

Cada posible cliente muestra su última actividad [!DNL Marketo] junto con el historial reciente. La actividad puede mostrar cómo llegó un posible cliente, por ejemplo **[!UICONTROL Se agregó desde la campaña por lotes]**.

Marketing Highlights está disponible en todas las regiones de producción. Para enviar posibles clientes con el paso de flujo **[!UICONTROL Enviar a Marketo Qualifier]**, consulte [Configurar elementos destacados de marketing](marketing-highlights-setup.md).

## Revisar detalles del cliente potencial

Para abrir el perfil de un cliente potencial, seleccione el cliente potencial. Revise la información relevante antes de ponerse en contacto con el cliente potencial:

* **Resumen de persona de IA**: instantánea escrita por IA del posible cliente o contacto y su participación reciente. Utilice el resumen para comprender a la persona rápidamente antes de revisar las actividades individuales. Los resúmenes personales de IA están disponibles en las instancias que ejecutan [!DNL Marketo Optimizer] Prime o Ultimate.
* **Lista de actividades**: una lista cronológica que muestra los últimos 90 días de actividad de marketing.
* **Vista de escala de tiempo**: una escala de tiempo visual que muestra los últimos 90 días de participación de marketing en todos los canales.
* **Contenido visto**: páginas web y recursos que el cliente potencial vio. Para abrir un elemento, selecciónelo.

### Generar preparación de reunión

Además del resumen de la persona de IA permanente, puede generar una preparación de reunión adaptada a una llamada específica desde la pestaña **[!UICONTROL Investigación de la reunión]**, junto a **[!UICONTROL Investigación de la cuenta]**.

La preparación para la reunión combina la investigación web sobre el cliente potencial y su compañía con la evidencia de estudios de casos sobre clientes de igual a igual que utilizan el producto que está vendiendo. Los puntos de conversación del caso práctico pueden incluir resultados medibles para los clientes. Las fuentes se combinan en una breve clasificación de los puntos de conversación por relevancia. Cada tema de conversación identifica si proviene de estudios de casos, investigación web o ambos. Si no hay evidencia relevante de estudio de caso disponible, la preparación de la reunión utiliza la investigación web.

* **Basado en objetivos**: si el cliente potencial está inscrito en un flujo de trabajo saliente en ejecución, selecciónelo. La preparación se alinea con el objetivo de ese flujo de trabajo saliente, como reservar una reunión o volver a atraer al posible cliente.
* **Mensaje personalizado**: escriba el tema para el que desea prepararse, por ejemplo `Focus on renewal risk` o `Prepare for a technical deep dive with their IT leader`. La preparación coincide con el mensaje. La opción de mensaje personalizado está disponible siempre que el cliente potencial no esté en un flujo de trabajo saliente en ejecución.

La información sigue la meta del flujo de trabajo saliente o la petición de datos personalizada que elija. La forma de generar la preparación de la reunión no cambia.

>[!MORELIKETHIS]
>
>* [Cuentas](accounts.md)
>* [Flujos de trabajo salientes](outbound-workflows.md)
>* [Chat de IA](ai-assistant.md)
