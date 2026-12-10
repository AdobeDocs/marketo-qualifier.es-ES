---
title: Crear y administrar flujos de trabajo salientes
description: Obtenga información sobre cómo crear flujos de trabajo salientes, escribir y obtener una vista previa de correos electrónicos de puntos de contacto personalizados, y revisar la divulgación en [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/n3FbuiM2zF9QSqaKx1bhBSdbsf-w7vEsEGjCQTBo3g4'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: abf46024-b86e-4240-96ee-3f23636dfc27
    internal-label: Outbound Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '5279'
ht-degree: 0%
---

# Flujos de trabajo salientes

Un flujo de trabajo saliente es una cadencia de alcance orientada a objetivos. El objetivo y los criterios de segmentación se definen. A continuación, IA propone una cadencia multitáctil. Escriba el contenido del correo electrónico usted mismo, utilice secciones escritas por IA o combine ambas. Antes de activar la cadencia, revise y apruebe cada correo electrónico.

Para examinar sus flujos de trabajo, seleccione **[!UICONTROL Flujos de trabajo salientes]** en el panel de navegación izquierdo.

![Página de aterrizaje de flujos de trabajo salientes con la pestaña Examinar y la tabla de flujo de trabajo](assets/outbound-workflows-default.png){width="800" zoomable="yes"}

Un flujo de trabajo saliente conecta cuatro elementos:

* **Objetivo**: el resultado que desea obtener de la divulgación, como reservar una llamada de contacto o aumentar el registro de eventos.
* **Filtros de segmentación**: condiciones que determinan qué clientes potenciales son elegibles.
* **Cadencia de punto de contacto**: la secuencia ordenada de pasos de correo electrónico, llamada de teléfono y LinkedIn In InMail.
* **Contenido de correo electrónico personalizado**: copia fija, tokens de personalización, preguntas de datos y secciones escritas por IA que se resuelven para cada posible cliente.

La API utiliza el objetivo para sugerir filtros de direccionamiento, diseñar la cadencia, redactar mensajes de punto de contacto y personalizar cada correo electrónico generado.

## Conceptos clave

| Concepto | Descripción |
| --- | --- |
| **Flujo de trabajo saliente** | Una actividad saliente reutilizable definida por un objetivo, filtros de objetivo, cadencia y configuración. |
| **Meta** | Lo que debe lograr el alcance. |
| **Punto de contacto** | Un paso en la cadencia (correo electrónico, llamada de teléfono o LinkedIn In InMail), programado en relación con la inscripción. |
| **Contenido de punto de contacto** | El asunto y el cuerpo que configure para un paso del correo electrónico, incluido texto fijo, tokens de personalización, preguntas de datos e instrucciones de IA. |
| **Token de Personalization** | Un marcador de posición para un campo CRM o Marketo, con texto predeterminado opcional cuando el cliente potencial no tiene valor. |
| **Pregunta de datos** | Una pregunta cuya respuesta se recupera de los datos de Marketo del cliente potencial y se inserta en el correo electrónico. |
| **instrucción de IA** | Instrucciones para una sección específica que AI escribe para cada posible cliente, mientras que el texto fuera de la instrucción permanece tal y como está escrito. |
| **Vista previa** | Un correo electrónico de ejemplo generado para un cliente potencial seleccionado para que pueda comprobar el punto de contacto antes de añadir clientes potenciales. La vista previa no envía un correo electrónico ni inscribe al cliente potencial. |
| **Cadencia** | La secuencia completa de puntos de contacto: cuántos, en qué orden y en qué días. |
| **Filtro de segmentación** | Condición que limita el flujo de trabajo saliente a un subconjunto de clientes potenciales. |
| **Borrador** | Un correo electrónico generado que aún no se ha aprobado. Cada borrador muestra si ha pasado todas las comprobaciones de calidad o si necesita ediciones. |
| **Comprobaciones de calidad** | Comprueba que los borradores generados por puntuación se corresponden con las instrucciones, la calidad de escritura y el formato antes de la aprobación. |
| **Razonamiento** | La explicación de la IA de cómo escribió un correo electrónico determinado, incluidas las señales y las fuentes de datos que utilizó. |
| **Inscripción** | Aprobación de los borradores de un cliente potencial, que activa la cadencia y pone en cola los correos electrónicos que se enviarán durante la ventana de envío del flujo de trabajo saliente. |

En las siguientes secciones se explica cómo crear un flujo de trabajo saliente, revisar los correos electrónicos generados, aprobar clientes potenciales y administrar los flujos de trabajo salientes.

## Crear un flujo de trabajo saliente

La experiencia de configuración compacta organiza la configuración del flujo de trabajo en torno al objetivo, el objetivo, los puntos de contacto y la configuración. Utilice la sección de navegación para desplazarse entre ellos. Para generar correos electrónicos, guarde el flujo de trabajo y añada clientes potenciales.

1. En el panel de navegación izquierdo, seleccione **[!UICONTROL Flujos de trabajo de salida]**.
1. En la ficha **[!UICONTROL Examinar]**, seleccione **[!UICONTROL + Crear flujo de trabajo saliente]** en la esquina superior derecha.

Los administradores pueden asignar el flujo de trabajo saliente a un compañero de equipo en lugar de al administrador. Antes de iniciar el flujo de trabajo, seleccione **[!UICONTROL Asignar usuario]** en el menú desplegable y elija el usuario asignado.

### Defina su objetivo {#step-1-define-your-goal}

El objetivo define el resultado deseado y guía la segmentación, la cadencia y la generación de correo electrónico.

1. Para escribir tu propia meta, selecciona **[!UICONTROL Comenzar desde cero]**, o para usar una plantilla guardada, selecciona **[!UICONTROL Comenzar desde la plantilla]**.

1. Select es uno de los **[!UICONTROL objetivos recomendados]** que coinciden con su compañía. Cada recomendación incluye una breve explicación de por qué encaja. Para rellenar el objetivo, seleccione una recomendación. Para examinar el conjunto completo de recomendaciones, selecciona **[!UICONTROL Ver todas]** o ingresa tu propio objetivo. También puedes elegir de la lista **[!UICONTROL Metas populares]**.
1. Continúe con el direccionamiento.

Indique un resultado específico en la meta. Por ejemplo, escriba `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` en lugar de `Promote campaign automation`.

La IA conserva los requisitos de objetivo exactamente en los puntos de contacto generados. Incluya frases exactas, líneas de apertura o cierre obligatorias, sesiones con nombre y fechas, o una estructura específica cuando el contenido generado debe conservarlas.

### Configuración de filtros de direccionamiento {#step-2-configure-targeting-filters}

Los filtros de segmentación definen qué clientes potenciales son aptos. Cuando se agregan perspectivas más adelante, sólo aparecen en la lista de selección los posibles clientes que coinciden con estos filtros.

Describa los posibles clientes o contactos de CRM a los que desea ponerse en contacto en un lenguaje sencillo. Por ejemplo, escriba `Contacts with open opportunities closing in the next 30 days` o use un mensaje de ejemplo integrado. [!DNL Adobe Marketo Qualifier] convierte la descripción en filtros que puede revisar y editar antes de guardar. Si parte de la descripción no se puede convertir en un filtro, se marca para que pueda revisar la condición en lugar de ignorarla sin saberlo.

El generador de filtros usa la misma experiencia que [Filtros de resaltados de marketing](prospects.md#filter-by-marketing-highlights) en la página de clientes potenciales. Utilícela para agregar, editar o borrar condiciones.

1. Revise los filtros generados a partir de la descripción o seleccione un filtro para añadir una condición manualmente.
1. Elija el operador e introduzca o seleccione los valores para cada condición.
1. Añada, edite o borre condiciones para restringir la audiencia.
1. Select **[!UICONTROL Previsualizar posibles clientes]** o **[!UICONTROL Previsualizar contactos]** para ver qué posibles clientes coinciden.
1. Revise la vista previa y ajuste los filtros si es necesario antes de continuar a los puntos de contacto.

Los objetivos pueden utilizar el tipo de actividad, la puntuación, la clasificación y otros atributos disponibles. Combine criterios con [!DNL AND] o [!DNL OR] y use operadores como igual a, contiene, mayor que, menor que y entre.

Todos los filtros de las listas **[!UICONTROL Posibles clientes]** y **[!UICONTROL Contactos]** se pueden usar en los objetivos, incluidos los campos de cuenta, oportunidad, registro vinculado y número, el estado del flujo de trabajo y las categorías de contactos. Los administradores eligen qué campos CRM se pueden filtrar en [asignación entrante](integrations.md#map-crm-fields-inbound-mapping).

Todos los filtros de objetivo se guardan con el flujo de trabajo y se aplican automáticamente cuando se añaden posibles clientes. [Las sugerencias del agente](tasks.md#agent-suggestions) utilizan el mismo conjunto completo de filtros, por lo que los posibles clientes recomendados coinciden con los criterios de segmentación.

### Obtener recomendaciones de Aspectos destacados de marketing {#automatically-enroll-prospects-from-marketing-highlights}

Un flujo de trabajo saliente puede evaluar los posibles clientes y la actividad de Marketing Highlights según sus criterios de segmentación. Envíe posibles clientes desde un déclencheur o lote de campañas inteligentes con el paso de flujo **[!UICONTROL Enviar a Marketo Qualifier]** en [!DNL Marketo Engage]. Ver [Configurar aspectos destacados de marketing](marketing-highlights-setup.md).

Cuando coinciden los criterios, [!DNL Marketo Qualifier] resuelve el propietario del posible cliente de Salesforce o Microsoft Dynamics 365 y recomienda el posible cliente solo al representante asignado. Los posibles clientes no se inscriben automáticamente.

Las recomendaciones siguen esta secuencia:

1. El representante define los criterios de segmentación del flujo de trabajo.
1. Un posible cliente llega a Marketing Highlights desde una campaña inteligente de Marketo Engage.
1. Marketo Qualifier hace coincidir el posible cliente con su propietario de CRM y evalúa el posible cliente y la actividad con los flujos de trabajo aptos del propietario.
1. Cuando coinciden los criterios, el propietario asignado recibe una recomendación en **[!UICONTROL Tareas]** > **[!UICONTROL Sugerencias del agente]**.
1. El propietario asignado revisa el cliente potencial recomendado y genera mensajes de correo electrónico; a continuación, [aprueba e inscribe al cliente potencial](#approve-and-enroll-prospects) antes de que comience el contacto.

Si otro representante ya se está poniendo en contacto con el posible cliente, [!DNL Marketo Qualifier] muestra una advertencia antes de que se inicie el alcance duplicado.

### Configuración de puntos de contacto {#step-3-generate-and-review-touchpoints}

Después de configurar el direccionamiento, la IA analiza el objetivo y los criterios de direccionamiento, define la cadencia y sugiere contenido para cada punto de contacto. La cadencia puede incluir pasos de correo electrónico, llamada de teléfono y LinkedIn In InMail.

Para configurar un correo electrónico durante la creación del flujo de trabajo, abra **[!UICONTROL Puntos de contacto]**, seleccione su paso en la secuencia y seleccione **[!UICONTROL Editar]**. Para cambiar un flujo de trabajo existente, abra **[!UICONTROL Configuraciones]** > **[!UICONTROL Objetivos y puntos de contacto]** y seleccione el paso de correo electrónico.

![Editor de puntos de contacto con un asunto, una copia fija, un token de CRM con texto predeterminado, una instrucción de IA y un vínculo de reserva](assets/touchpoint-editor-content.png){width="800" zoomable="yes"}

El editor le permite controlar qué partes permanecen fijas y qué partes cambian para cada posible cliente:

| Contenido | Qué sucede con cada posible cliente |
| --- | --- |
| Texto fijo | Su redacción se mantiene tal como está escrita. |
| Token de Personalization | El valor del campo CRM o Marketo seleccionado reemplaza al token, o su texto predeterminado se utiliza cuando falta el valor. |
| Pregunta de datos | La respuesta de los datos de Marketo del cliente potencial se inserta en el correo electrónico. |
| Instrucción de IA | AI escribe la sección marcada siguiendo sus instrucciones y el contexto disponible del cliente potencial. |
| Vínculo de reserva | El vínculo de reserva configurado se inserta con el texto para mostrar que elija. |

Un correo electrónico sin instrucciones de IA es un correo electrónico estático: su cuerpo mantiene la redacción, con los marcadores de posición de personalización rellenados. No hay ninguna configuración de correo electrónico estático independiente. Un asunto en blanco se maneja por separado: AI escribe una línea de asunto para cada posible cliente, incluso cuando usted mismo escribió el cuerpo.

Para ver una explicación interactiva del editor sin cambiar el contenido, expande **[!UICONTROL Ver cómo funciona]**.

#### Escriba el asunto y el cuerpo

1. Para usar tu propio asunto, escríbelo en **[!UICONTROL Asunto]**.

   Puede incluir tokens de personalización en el asunto. Deje el asunto en blanco si desea que AI lo escriba para cada posible cliente.

1. Escriba el texto principal que desea mantener sin cambios.
1. Utilice la barra de herramientas de formato para aplicar énfasis, listas, alineación o vínculos.
1. Añada tokens de personalización, preguntas de datos o secciones escritas por IA donde el contenido debe variar.

La firma de correo electrónico configurada en [Configuración de perfil](profile-settings.md#email-settings) se anexa automáticamente. Evite escribir la misma firma en cada punto de contacto.

#### Insertar tokens de personalización y texto de reserva

Utilice tokens para valores que ya existen en CRM o Marketo, en lugar de pedir a AI que invente un nombre, un título o una compañía.

1. Coloque el cursor donde el valor deba aparecer en el asunto o en el cuerpo.
1. Select **[!UICONTROL Personalizar]** y, a continuación, elegir **[!UICONTROL CRM]** o **[!UICONTROL Marketo]**.
1. Busque o examine los campos disponibles y seleccione un token.

   Los campos CRM se agrupan por objeto de origen, incluidos **[!UICONTROL Posible cliente]**, **[!UICONTROL Contacto]** y **[!UICONTROL Cuenta]**. Compruebe el origen cuando varios objetos tengan campos con el mismo nombre.

1. Para controlar un valor de campo que falta, escriba el texto de reserva en **[!UICONTROL Valor predeterminado]** y seleccione **[!UICONTROL Agregar valor predeterminado]**.

   Por ejemplo, use `there` como valor predeterminado para un token de nombre, de modo que el saludo indique `Hello there,` cuando falte el nombre.

   ![Editor de valores predeterminado para un token de nombre de CRM con texto de reserva](assets/touchpoint-token-fallback.png){width="800" zoomable="yes"}

1. Para cambiar la reserva más adelante, seleccione el token insertado, edite **[!UICONTROL Valor predeterminado]** y seleccione **[!UICONTROL Actualizar]**.

También puede escribir `/` en el asunto o en el cuerpo para abrir la inserción del token.

Para los posibles clientes, los tokens de contacto y cuenta utilizan los registros vinculados del posible cliente. Por ejemplo, utilice un token de puesto de trabajo de contacto para personalizar el correo electrónico de un posible cliente con la función del contacto vinculado. Los tokens de CRM para campos que se vinculan a otro registro insertan el nombre de ese registro, como el nombre de la campaña, en lugar de su ID.

#### Inserción de una pregunta de datos

Utilice una pregunta de datos cuando necesite una respuesta sobre la actividad de Marketo del cliente potencial en lugar de un único campo almacenado. Por ejemplo, pregunte por la participación significativa más reciente del posible cliente o por el último evento al que asistió.

1. Coloque el cursor donde debería aparecer la respuesta y seleccione **[!UICONTROL Personalizar]** > **[!UICONTROL Marketo]**.

   ![Menú de personalización de Marketo con preguntas de datos sugeridas y la opción Escriba su propia pregunta](assets/touchpoint-marketo-questions.png){width="800" zoomable="yes"}

1. Select tiene una pregunta sugerida, como **[!UICONTROL Participación reciente]**, o selecciona **[!UICONTROL Escriba su propia pregunta]** y escriba la pregunta en el marcador de posición insertado.
1. Previsualice el punto de contacto de los posibles clientes con y sin actividad relevante antes de utilizar la respuesta en alcance.

Mantenga la copia que la rodea apropiada para la respuesta. Una pregunta inserta una respuesta en su posición; utilice una instrucción de IA en su lugar cuando desee que AI escriba una oración o un párrafo completo.

#### Agregar secciones escritas por IA

Utilice las instrucciones de IA solo para las partes que deben escribirse para cada cliente potencial. Mantener la redacción aprobada fuera de la instrucción.

1. Para agregar una instrucción nueva, coloque el cursor en el cuerpo y seleccione **[!UICONTROL Escribir con IA]**.
1. Introduzca lo que AI debe escribir en la sección resaltada.

   Por ejemplo, escriba `Write one brief sentence about lead qualification for a software marketing leader. Use no claims about recent activity.`

1. Para convertir el texto existente en una instrucción, seleccione ese texto y seleccione **[!UICONTROL Escribir con IA]**.
1. Previsualice el correo electrónico para comprobar tanto la sección escrita por IA como la copia fija que la rodea.

El editor muestra un recuento de tokens de personalización e instrucciones de IA debajo del cuerpo. Utilice el resaltado y los recuentos para comprobar que el texto que desea enviar textualmente no se ha marcado como instrucción de inteligencia artificial.

Para ajustar la guía de escritura compartida, seleccione **[!UICONTROL Personalizar estilo de escritura]** encima de la secuencia y, a continuación, abra **[!UICONTROL Instrucciones de correo electrónico]** en la configuración del perfil. Consulte [Contexto de borrador de correo electrónico](profile-settings.md#email-drafting-context).

#### Inserte el vínculo de reserva

Configure el vínculo de reserva en [Configuración del perfil](profile-settings.md#calendar-configuration) antes de utilizarlo en el alcance.

1. Coloque el cursor donde desee el vínculo y seleccione **[!UICONTROL Insertar vínculo de reserva]**.
1. En **[!UICONTROL Mostrar como]**, escriba el texto que debe ver el destinatario.

   Por ejemplo, escriba `Explore lead qualification together` o déjelo vacío para usar **[!UICONTROL Reservar una reunión]**.

1. Select **[!UICONTROL Agregar etiqueta]**.

Para cambiar el texto más adelante, seleccione el marcador de posición de vínculo de reserva y actualice su etiqueta. Consulte [Reserva de reunión](#meeting-booking) para obtener información sobre el comportamiento y el seguimiento de reservas.

#### Previsualización de un correo electrónico para un cliente potencial

Previsualice cada punto de contacto de correo electrónico antes de añadir posibles clientes. La vista previa solo genera una muestra; no envía un correo electrónico ni inscribe al cliente potencial seleccionado.

1. En el paso del correo electrónico, cambie de **[!UICONTROL Editar]** a **[!UICONTROL Vista previa]**.
1. Junto a **[!UICONTROL Para]**, seleccione **[!UICONTROL Elegir origen del cliente prospecto]**.
1. Elija **[!UICONTROL posibles clientes]**, **[!UICONTROL Contactos]**, **[!UICONTROL Lista de personas]** o **[!UICONTROL Aspectos destacados de marketing]** y, a continuación, seleccione un cliente potencial.
1. Espere a que termine la vista previa y revise el asunto y el cuerpo resueltos.

   Compruebe las secciones de redacción fija, valores de token, texto de reserva, respuestas de datos y escrito por IA. Compruebe también que un vínculo de reserva configurado y su firma aparecen como están previstos.

   ![Vista previa de punto de contacto finalizada para un posible cliente ficticio, con saludo de reserva y una frase escrita por IA](assets/touchpoint-preview-result.png){width="800" zoomable="yes"}

1. Para restringir el resultado, regresa a **[!UICONTROL Editar]**, cambia el contenido y cambia a **[!UICONTROL Vista previa]** nuevamente.
1. Repita el proceso con algunos posibles clientes, incluidos los clientes con valores de campo que faltan.

>[!NOTE]
>
>Una vista previa no es el correo electrónico final guardado para la divulgación. Los correos electrónicos finales se generan cuando se añaden clientes potenciales y los datos o el contexto actualizados pueden cambiar el contenido. La vista previa no reemplaza a [al revisar y aprobar los correos electrónicos finales](#review-and-refine-generated-emails).

#### Configuración del retraso del punto de contacto

En **[!UICONTROL Enviar]**, seleccione **[!UICONTROL Ahora]** sin esperar. Para agregar un retraso, selecciona **[!UICONTROL Después de]**, ingresa una cantidad y elige **[!UICONTROL Días]**, **[!UICONTROL Horas]** o **[!UICONTROL Minutos]**. El retraso es relativo a la inscripción en el primer punto de contacto o la finalización del punto de contacto anterior para pasos posteriores. La ventana de envío del flujo de trabajo sigue controlando cuándo se pueden enviar correos electrónicos.

#### Regeneración de la cadencia

Si la cadencia no es la deseada, seleccione **[!UICONTROL Volver a generar]** e introduzca una instrucción de refinamiento. Por ejemplo:

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

AI reescribe la cadencia completa en función de sus instrucciones. Para ajustar un punto de contacto de correo electrónico, edite su contenido en lugar de regenerar toda la cadencia.

#### Uso del Centro de conocimiento en las indicaciones

Si su organización ha creado un manual de [Centro de conocimiento](admin-settings.md#knowledge-center), consulte la guía en una instrucción de IA. Asigne un nombre al documento y describa el contexto que desea utilizar. Por ejemplo, escriba `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`.

Cuando la cadencia y el contenido estén listos, continúe con la configuración.

Refine y previsualice el contenido del punto de contacto antes de generar correos electrónicos de clientes potenciales. Se utiliza la misma plantilla para cada cliente potencial seleccionado.

### Configuración del flujo de trabajo saliente {#step-4-configure-outbound-workflow-settings}

La sección **[!UICONTROL Configuración]** controla cómo se ejecuta el flujo de trabajo saliente.

![Panel de configuración](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Revise **[!UICONTROL nombre de flujo de trabajo saliente]** y cámbielo si es necesario.
1. En **[!UICONTROL Máximo de clientes potenciales por flujo de trabajo saliente]**, confirme el número máximo de clientes potenciales que el flujo de trabajo saliente puede administrar a la vez.
1. Establece la ventana de **[!UICONTROL envío]** para las horas en las que se permite enviar correos electrónicos salientes.
1. Select especifica los días de la semana en los que se pueden enviar correos electrónicos. Para evitar envíos de fin de semana, selecciona solo los días de la semana en lugar de usar una configuración **[!UICONTROL Omitir fines de semana]** por separado.
1. Elija si desea enviar durante las horas más activas de cada posible cliente.
1. Para detener automáticamente los puntos de contacto de seguimiento una vez que el posible cliente reserve una reunión, active **[!UICONTROL Pausa para reserva de reuniones]**.
1. Elija si desea utilizar la zona horaria de cada posible cliente o la del flujo de trabajo saliente **[!UICONTROL Time zone]** para el tiempo de envío. Si utiliza la zona horaria del flujo de trabajo saliente, confirme que coincide con la audiencia.
1. En **[!UICONTROL Permisos]**, mantenga **[!UICONTROL Privado]** (predeterminado) o seleccione **[!UICONTROL Compartido con todos]**. Para obtener más información, consulte [Compartir un flujo de trabajo saliente](#share-an-outbound-workflow).
1. Select **[!UICONTROL Guarde y agregue clientes potenciales]** para abrir la vista de selección de clientes potenciales.

Para revertir la ventana de envío, zona horaria, días, reglas de seguimiento y de Fuera de la oficina, visibilidad y cadencia de sugerencias a sus valores predeterminados, active **[!UICONTROL Restablecer a la configuración predeterminada]**. El nombre del flujo de trabajo saliente se deja sin cambiar.

Un administrador configura el pie de página de exclusión de forma global, que se aplica a los correos electrónicos salientes independientemente de la configuración del flujo de trabajo saliente. Consulte [Configurar la exclusión de correo electrónico global](integrations.md#configure-global-email-opt-out).

### Añadir clientes potenciales e iniciar la generación de correo electrónico {#step-5-add-prospects-and-start-email-generation}

Después de guardar, agregue posibles clientes desde la vista de selección. Se aplican los filtros de objetivo configurados.

También puede agregar posibles clientes a un flujo de trabajo saliente existente desde una [lista de audiencia inteligente (Beta)](smart-audience.md#add-leads-to-an-outbound-workflow). Revise los posibles clientes y el flujo de trabajo seleccionados antes de confirmar. La adición de posibles clientes no reemplaza los pasos de revisión y aprobación de correo electrónico que se describen a continuación.

1. Revise la lista.

   Las filas suelen incluir el nombre del cliente potencial, la cuenta, el correo electrónico, el puesto, el estado de participación y el estado del cliente potencial.

1. Ajuste los filtros aquí si necesita expandir o reducir la lista.
1. Clientes potenciales de Select que utilizan las casillas de verificación.

   Utilice la casilla de verificación select-all para seleccionar prospectos de forma masiva. Para seleccionar un rango, seleccione un cliente potencial, mantenga pulsada la tecla Mayús y seleccione otro para incluir los clientes potenciales aptos entre ellos en el orden de lista actual.

   Compruebe el recuento seleccionado antes de continuar. Puede anular la selección de posibles clientes individuales o borrar la selección. Su selección se mantiene mientras se desplaza por la misma lista o página y se transfiere a **[!UICONTROL Revisar puntos de contacto]**. Los clientes potenciales no elegibles siguen sin estar disponibles, con el motivo mostrado.

1. Para iniciar la generación de correo electrónico por cliente potencial, seleccione **[!UICONTROL Siguiente: revisar los puntos de contacto]**.

AI genera un correo electrónico personalizado para cada cliente potencial y punto de contacto de correo electrónico seleccionados. Los puntos de contacto de Phone y LinkedIn In InMail siguen siendo pasos programados.

La página **[!UICONTROL Revisar puntos de contacto]** muestra el progreso a medida que los borradores se escriben, verifican y puntúan. El **[!UICONTROL resumen de generación]** muestra cuántos borradores de posibles clientes están listos mientras el resto se sigue escribiendo. El gráfico se rellena cuando terminan las comprobaciones y la página se actualiza automáticamente sin necesidad de actualizar. Para continuar trabajando durante la generación, seleccione **[!UICONTROL Notificar cuando esté listo]**.

Para cada cliente potencial, Marketo Qualifier resuelve las preguntas de datos y los tokens de personalización del punto de contacto y genera cualquier sección escrita por IA. Las instrucciones de IA pueden utilizar datos de persona y cuenta, historial de participación y noticias recientes. El texto fijo fuera de esas instrucciones permanece tal como está escrito.

Los correos electrónicos generados utilizan cualquier dato adicional guardado en un cliente potencial, incluidos los [campos personalizados importados con el cliente potencial](prospects.md#build-your-prospect-list), por lo que los borradores son más relevantes. No hay una lista fija de campos admitidos, y los campos nuevos o personalizados funcionan sin una configuración adicional. La inteligencia artificial aplicada utiliza estos datos cuando son relevantes; si un cliente potencial no tiene datos adicionales, la generación de correo electrónico funciona como antes.

Los correos electrónicos también se pueden generar en el idioma del posible cliente, con saludos correctos, frases naturales y tono comercial. Los idiomas admitidos son francés, alemán, español y más.

## Revisar y perfeccionar correos electrónicos generados

La página **[!UICONTROL Revisar puntos de contacto]** le ayuda a encontrar borradores que requieren atención antes de aprobar el alcance. [!DNL Marketo Qualifier] comprueba los borradores generados y reescribe automáticamente un borrador que pasa por alto una comprobación de calidad. A continuación, lo vuelve a comprobar. Si todavía no recibe un cheque, se marca al posible cliente para su revisión. Los clientes potenciales marcados no pueden aprobarse y sus correos electrónicos no se enviarán hasta que corrija los borradores o [omita la revisión](#skip-review-for-a-flagged-prospect).

1. Para abrir **[!UICONTROL Revisar puntos de contacto]** desde la vista de detalles del flujo de trabajo saliente, seleccione **[!UICONTROL Revisar borradores]** en el banner.
1. Revise **[!UICONTROL Resumen de generación]**. Muestra el porcentaje y el número de posibles clientes cuyos borradores pasaron cada comprobación, con los posibles clientes agrupados por preparación.

   ![Resumen de generación con grupos de preparación para borradores y puntuaciones en cinco comprobaciones de calidad](assets/review-touchpoints-quality-checks.png){width="800" zoomable="yes"}

1. Para enfocar la lista de clientes potenciales, seleccione un grupo:

   * **[!UICONTROL Pasó todas las comprobaciones]**: cada borrador pasó todas las comprobaciones de calidad.
   * **[!UICONTROL Marcado para revisión]**: al menos un borrador tiene una comprobación que revisar y corregir antes de enviarlo.
   * **[!UICONTROL No generado]**: no se pudieron escribir los borradores. Para saber por qué, seleccione el cliente potencial.

1. Para cargar los puntos de contacto de un cliente potencial a la derecha, seleccione su nombre en la lista de la izquierda. Para volver a la lista completa, seleccione **[!UICONTROL Ver todos los posibles clientes]**.
1. Para leer la línea de asunto y el cuerpo completos de un punto de contacto, expándalo.

### Revisar controles de calidad

El gráfico **[!UICONTROL Comprobaciones de calidad]** puntúa los borradores de 0 a 100 en cinco comprobaciones:

* **[!UICONTROL Coincidencia de instrucciones de flujo de trabajo]**: El grado en que el borrador sigue sus instrucciones de punto de contacto, con afirmaciones fácticas respaldadas por la información disponible.
* **[!UICONTROL Coincidencia de instrucciones personalizadas]**: Qué tan bien sigue el borrador tus instrucciones personalizadas de tono, redacción y estilo de escritura.
* **[!UICONTROL Preparación para copiar]**: Si el asunto y el cuerpo contienen una copia final para el destinatario, con la personalización resuelta y el material interno no incluido.
* **[!UICONTROL Estilo de escritura natural]**: Indica si el borrador evita el lenguaje enlatado y el fraseo formulista.
* **[!UICONTROL Corrección de formato]**: Indica si el borrador evita guiones largos y listas rotas no solicitados, e incluye vínculos de reunión correctamente colocados y con formato cuando es necesario.

Para encontrar dónde los borradores necesitan trabajo, compare **[!UICONTROL Todos los posibles clientes]**, **[!UICONTROL Superó todas las comprobaciones]** y **[!UICONTROL Marcado para revisión]**. Para ver lo que mide un cheque y la puntuación de cada grupo, elija el cheque.

Cada punto de contacto muestra **[!UICONTROL se han superado todas las comprobaciones]** o **[!UICONTROL se necesitan modificaciones]**. Para un cliente potencial marcado, un banner identifica cuántas comprobaciones deben revisarse y vincula a los pasos afectados.

1. Para abrir el punto de contacto afectado, seleccione su vínculo de paso en el titular.
1. Expanda el punto de contacto marcado **[!UICONTROL Ediciones necesarias]**.
1. En **[!UICONTROL Razonamiento]**, revise la **[!UICONTROL cita del borrador]**, el **[!UICONTROL problema]** y la **[!UICONTROL corrección sugerida]**.
1. Edite o vuelva a escribir el borrador y, a continuación, revise el resultado antes de aprobarlo.

### Omitir la revisión de un cliente potencial marcado

Omita la revisión solo después de leer los borradores marcados y decidir que son adecuados para enviarlos por escrito. Al omitir la revisión, se anulan las comprobaciones marcadas y se marca el cliente potencial **[!UICONTROL Aprobado y listo para enviar]**.

1. Select muestra el cliente potencial marcado y lee los puntos de contacto afectados.
1. Select **[!UICONTROL Omitir revisión]** en el banner.
1. Revise la confirmación y confirme que desea omitir la revisión.

La acción se ha registrado en la **[!UICONTROL actividad]** del posible cliente. Para revertirlo, seleccione **[!UICONTROL Deshacer]** en el mensaje de confirmación.

### Reescribir borradores de clientes potenciales seleccionados

Para cambiar los borradores de varios clientes potenciales sin reiniciar el flujo de trabajo saliente, use **[!UICONTROL Reescribir]**.

1. En **[!UICONTROL Revisar puntos de contacto]**, seleccione clientes potenciales usando sus casillas de verificación.
1. Select **[!UICONTROL Reescribir]**.
1. Para los clientes potenciales con borradores existentes, elija todos los puntos de contacto o puntos de contacto específicos. Agregue instrucciones personalizadas si es necesario, como `Focus on the prospect's recent funding round`.
1. Confirme la reescritura y, a continuación, revise los nuevos borradores y los resultados de la comprobación de calidad.

Para los posibles clientes en **[!UICONTROL No generado]**, la reescritura genera borradores para todos los puntos de contacto mediante las instrucciones de punto de contacto del flujo de trabajo saliente. Puede seleccionar estos clientes potenciales junto con los que ya tienen borradores. La selección del punto de contacto y las instrucciones personalizadas se aplican a los borradores existentes; los demás posibles clientes reciben borradores para todos los puntos de contacto.

Para reescribir un solo correo electrónico en el editor, usa **[!UICONTROL Generar con IA]**.

### Lea el razonamiento de IA

Para cada correo electrónico generado, **[!UICONTROL Reasoning]** explica cómo la IA creó ese mensaje, incluidas las señales, los atributos y las fuentes. Revise esta información y valide la personalización antes de aprobarla.

### Editar correos electrónicos directamente

Para cambios pequeños de redacción o de tono:

1. Para abrir el editor, seleccione el icono **[!UICONTROL Editar]** en el punto de contacto expandido.
1. Edite la línea de asunto o el cuerpo.
1. Seleccione **[!UICONTROL Guardar]**.

### Refinamiento de correos electrónicos con IA

Para cambios estructurales o de énfasis, use **[!UICONTROL Generar con IA]**. AI reescribe el correo electrónico y mantiene su contexto de personalización.

1. En el editor de correo electrónico, seleccione **[!UICONTROL Generar con IA]**.

1. Introduzca una instrucción de borrado, por ejemplo:
   * `Make it shorter and more direct. Keep it under 100 words.`
   * `Focus more on the prospect's role and how the solution helps them specifically.`
   * `Change the call-to-action to suggest a 15-minute introductory call instead.`
1. Revise la revisión y edítela si es necesario.
1. Seleccione **[!UICONTROL Guardar]**.

>[!TIP]
>
>Utilice ediciones directas para los cambios de redacción y tono. Use **[!UICONTROL Generar con IA]** para reescribir el correo electrónico.

## Aprobar e inscribir clientes potenciales

La aprobación activa la cadencia de un cliente potencial. El sistema no envía correos electrónicos a un cliente potencial hasta que usted los aprueba e inscribe.

Para un cliente potencial marcado, corrija los borradores antes de la aprobación o use [Omitir revisión](#skip-review-for-a-flagged-prospect) para anular las comprobaciones marcadas. Omitir revisión marca al posible cliente **[!UICONTROL Aprobado y listo para enviar]**.

1. En **[!UICONTROL Revisar puntos de contacto]**, seleccione los posibles clientes cuyos correos electrónicos ha revisado y está listo para enviar.

   Utilice casillas de verificación individuales o la casilla de verificación select-all. Compruebe el recuento seleccionado, anule la selección de cualquier posible cliente que no esté listo para aprobar o borre la selección y vuelva a empezar.

1. Select **[!UICONTROL Apruebe e inscriba a los posibles clientes]** en la esquina inferior derecha.

La selección de los posibles clientes no aprueba sus correos electrónicos ni envía mensajes de divulgación. Los requisitos de aprobación e idoneidad se aplican a las selecciones masivas como a los posibles clientes individuales.

Los correos electrónicos aprobados se envían según los días seleccionados, la ventana de envío, la opción de horas activas y la configuración de zona horaria del flujo de trabajo saliente. Un punto de contacto con retraso cero envía inmediatamente; cada otro punto de contacto sigue su retraso configurado. Los clientes potenciales que esperan aprobación permanecen disponibles en **[!UICONTROL puntos de contacto de revisión]**, agrupados bajo **[!UICONTROL Superado todas las comprobaciones]** o **[!UICONTROL Marcado para revisión]**. Los clientes potenciales sin borradores aparecen en **[!UICONTROL No generado]**.

## Compartir un flujo de trabajo saliente

Cada flujo de trabajo saliente tiene una configuración **[!UICONTROL Permissions]**. Los flujos de trabajo salientes son **[!UICONTROL Privados]** de manera predeterminada. Para que un flujo de trabajo saliente esté disponible para el equipo, el propietario puede seleccionar **[!UICONTROL Compartido con todos]**.

>[!CAUTION]
>
>Compartir es permanente. Después de establecer un flujo de trabajo saliente en **[!UICONTROL Compartido con todos]**, no se puede volver a cambiar a **[!UICONTROL Privado]**.

En un flujo de trabajo saliente compartido, los compañeros de equipo pueden inscribir a sus propios posibles clientes. Cada persona puede administrar o pausar solo los clientes potenciales en los que se ha inscrito, incluso cuando se utilizan acciones masivas. El propietario del flujo de trabajo saliente por sí solo puede editar la configuración del nivel de plan, como la ventana de envío y la zona horaria. Esta configuración es de solo lectura para otros usuarios. Para cambiar los puntos de contacto en un flujo de trabajo saliente en ejecución, debe duplicarlo y editar la copia.

Cuando inscriba clientes potenciales en un flujo de trabajo saliente compartido, elija si el correo electrónico se envía como administrador de flujo de trabajo o como representante asignado de cada posible cliente.

Utilice estos filtros para mantener centrados los flujos de trabajo salientes compartidos y los resultados:

* En **[!UICONTROL clientes potenciales comprometidos]** y **[!UICONTROL Rendimiento]**, use **[!UICONTROL Inscrito por]** para filtrar los posibles clientes por el usuario que los inscribió. El filtro toma como valor predeterminado los posibles clientes que ha inscrito.
* En la ficha **[!UICONTROL Información general]** de la página Flujos de trabajo salientes, use **[!UICONTROL Inscrito por]** para filtrar los resultados. Consulte [Resumen de los flujos de trabajo salientes](#review-the-outbound-workflows-overview).
* En la ficha **[!UICONTROL Examinar]**, use el filtro para compartir para seleccionar **[!UICONTROL Compartido por mí]**, **[!UICONTROL Compartido conmigo]**, **[!UICONTROL Privado]** o **[!UICONTROL Todos]**.

## Revisar y enviar respuestas de borrador de IA

Cuando un cliente potencial responda a un correo electrónico de flujo de trabajo saliente, puede revisar, editar y enviar una respuesta de borrador de inteligencia artificial desde la vista **[!UICONTROL Clientes potenciales comprometidos]** del flujo de trabajo sin cambiar a Tareas. Para saber cómo el borrador usa el contexto de conversación y qué mensajes necesitan una respuesta personal, consulte [Responder a un cliente potencial con una sugerencia del agente](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Abra el flujo de trabajo saliente y seleccione **[!UICONTROL Clientes potenciales comprometidos]**.
1. Select agregó la etiqueta **[!UICONTROL AI draft reply to review]** junto a un cliente potencial.

   El icono de información de la etiqueta explica que el cliente potencial respondió y que hay un borrador listo. También puede encontrar el borrador debajo del correo electrónico al que responde en los puntos de contacto del posible cliente, con la etiqueta **[!UICONTROL Responder a este correo electrónico]**.

1. Lea el mensaje del posible cliente, que aparece encima de la respuesta sugerida.
1. Edite el borrador según sea necesario.
1. Select **[!UICONTROL Apruebe y envíe]** para enviar la respuesta o **[!UICONTROL Rechace la respuesta]** para descartarla.

   Después de realizar una de estas acciones, aparece una confirmación.

Para abrir la conversación completa por correo electrónico, selecciona **[!UICONTROL Ver hilo]**.

Cada borrador muestra su estado: **[!UICONTROL Revisión pendiente]**, **[!UICONTROL Enviado]**, **[!UICONTROL Rechazado]** o **[!UICONTROL Cancelado]**. Solamente el propietario asignado del cliente potencial puede aprobar o rechazar un borrador. Si no se puede actuar sobre un borrador, los botones no están disponibles y un mensaje explica por qué.

## Administración de respuestas fuera de la oficina

Cuando un cliente potencial responde con un mensaje fuera de la oficina, el flujo de trabajo saliente lo gestiona automáticamente.

* **Reanudación automática**: activada de forma predeterminada. Si la respuesta fuera de la oficina incluye una fecha de retorno, el flujo de trabajo saliente reanuda la cadencia en esa fecha. Si no se indica ninguna fecha de retorno, el flujo de trabajo saliente se reanuda después de un búfer de reanudación después de que su equipo pueda configurar.
* **Opciones manuales**: un representante aún puede seleccionar **[!UICONTROL Reanudar ahora]** o programar una fecha de reanudación específica. Ver [Administrar flujos de trabajo salientes existentes](#manage-existing-outbound-workflows).

### Solicitudes de exclusión en las respuestas

Cuando un cliente potencial solicita dejar de recibir correo electrónico, [!DNL Marketo Qualifier] marca automáticamente al cliente potencial como excluido. Este estado es el mismo estado **[!UICONTROL exclusión]** y el mismo distintivo que al seleccionar el vínculo de exclusión, y no se envían más puntos de contacto. Cualquier actualización de estado de CRM configurada funciona igual que para un vínculo de no participación.

Solo cuentan las solicitudes de borrado. Por ejemplo, &quot;no soy la persona adecuada&quot; o &quot;no ahora&quot; se gestiona como cualquier otra respuesta, no como una exclusión. No se necesita ninguna configuración; las exclusiones de respuesta funcionan junto con el vínculo de no participación configurado en [Configuración de administración](admin-settings.md#configure-global-email-opt-out).

## Duplicar un flujo de trabajo saliente

Puede duplicar un flujo de trabajo saliente que haya creado o que se haya compartido con usted. Duplíquelo desde la lista de flujos de trabajo salientes de la ficha **[!UICONTROL Browse]** o desde la vista de detalles del flujo de trabajo.

La copia incluye el objetivo, el objetivo, los puntos de contacto y la configuración originales, pero no sus posibles clientes. La copia comienza como **[!UICONTROL Borrador]** con permisos de **[!UICONTROL Privado]**, por lo que puede revisarla y editarla antes de agregar clientes potenciales o compartirla. El flujo de trabajo original y sus posibles clientes no se ven afectados.

Para cambiar los puntos de contacto de un flujo de trabajo saliente en ejecución, debe duplicarlo y editar la copia. Agregar clientes potenciales a la copia; los clientes potenciales ya inscritos en el original continúan en su cadencia sin interrupción. Cada flujo de trabajo tiene sus propios resultados en [rendimiento saliente](performance.md).

## Administrar flujos de trabajo salientes existentes

En la página **[!UICONTROL Flujos de trabajo salientes]**, la pestaña **[!UICONTROL Examinar]** muestra todos los flujos de trabajo salientes que tiene disponibles. Cada tarjeta muestra el objetivo, los puntos de contacto configurados y las métricas de rendimiento. Utilice esta vista para monitorizar flujos de trabajo salientes, revisar borradores, agregar clientes potenciales o duplicar un flujo de trabajo.

### Revise la información general sobre flujos de trabajo salientes

Para ver los resultados en los flujos de trabajo salientes, seleccione la pestaña **[!UICONTROL Información general]** en la página **[!UICONTROL Flujos de trabajo salientes]**.

![Información general sobre flujos de trabajo salientes con el filtro Inscrito por desactivado para mostrar los resultados de toda la organización](assets/outbound-workflows-overview.png){width="800" zoomable="yes"}

El filtro **[!UICONTROL Inscrito por]** toma el valor predeterminado de todos los usuarios, incluidos los administradores. Para ver los resultados de toda la organización, borre el filtro. Use **[!UICONTROL Período de tiempo]** para elegir la ventana de informes.

La descripción general incluye estos mosaicos:

* **[!UICONTROL Perspectivas activas]**
* **[!UICONTROL Correos electrónicos enviados]**
* **[!UICONTROL Aperturas de correo electrónico]**
* **[!UICONTROL Clics en correos electrónicos]**
* **[!UICONTROL Respuestas de correo electrónico]**
* **[!UICONTROL Reuniones reservadas]**

El gráfico **[!UICONTROL Actividad en el tiempo]** muestra la participación por correo electrónico y las reuniones reservadas durante el período seleccionado. **[!UICONTROL El posible cliente]** muestra los clientes potenciales comprometidos, activos y completados.

Los recuentos de mosaicos, gráficos y clientes potenciales comprometidos y activos siguen el filtro **[!UICONTROL Inscrito por]** y el período de tiempo seleccionado. **[!UICONTROL Perspectivas completadas]** es un recuento permanente y no sigue estos controles.

Para el mismo filtro y período de tiempo, **[!UICONTROL Perspectivas activas]** y **[!UICONTROL Reuniones reservadas]** coinciden con la ficha **[!UICONTROL Información general]** en [Rendimiento de salida](performance.md#overview-tab). Reuniones reservadas cuenta las reservas realizadas durante el período seleccionado, en lugar de los posibles clientes cuyo estado actual sea Reunión reservada.

## Bandeja de salida de correo

La [Bandeja de salida de correo electrónico](email-outbox.md) enumera los mensajes de correo electrónico automatizados enviados en su nombre y las respuestas.

## Reserva de reuniones

La página de reservas personales en [!DNL Adobe Marketo Qualifier] permite a los posibles clientes programar sus horas de apertura desde el calendario de Outlook o Google conectado. Los tiempos aparecen en el huso horario del posible cliente.

* **Vínculos de reserva**: conecta tu calendario y establece tu disponibilidad en [Configuración del perfil](profile-settings.md#calendar-configuration). Marketo Qualifier crea el vínculo de reserva y lo añade a los correos electrónicos de flujo de trabajo de salida. No es necesario crear, pegar ni mantener una dirección URL de programación.
* **Colocación de cadencia**: Marketo Qualifier inserta el vínculo de reserva en los puntos relevantes de una cadencia. Para colocarlo usted mismo, seleccione **[!UICONTROL Insertar vínculo de reserva]** en el editor de puntos de contacto e introduzca su propio texto en **[!UICONTROL Mostrar como]**, o déjelo vacío para mostrar **[!UICONTROL Reservar una reunión]**. Ver [Insertar el vínculo de reserva](#insert-your-booking-link).
* **Pausa para reservas**: cuando un cliente potencial reserva una reunión, **[!UICONTROL Pausa para reservas de reuniones]** detiene más seguimientos. Consulte [Paso 4: Configurar los parámetros de flujo de trabajo de salida](#step-4-configure-outbound-workflow-settings).

Los clientes potenciales introducen sus datos en un breve formulario de reserva y eligen un tiempo disponible. Los detalles del formulario se guardan en el cliente potencial en Marketo Qualifier y se envían a [!DNL Marketo Engage]. Después de realizar la reserva, el cliente potencial recibe el correo electrónico de confirmación configurado en su perfil. Puede incluir un vínculo de reunión de Microsoft Teams en la confirmación.

El vínculo de reserva funciona dondequiera que se comparta. Si un posible cliente reenvía su correo electrónico y un compañero hace la reserva a través del vínculo, la reunión se reserva con usted y se contabiliza para usted.

Cada reserva se registra y se vincula al flujo de trabajo saliente y al representante que la respalda. La lista de reuniones reservadas reúne al posible cliente, la fecha y hora de la reunión y al representante. Rastrear **[!UICONTROL reuniones reservadas]** en la página [Rendimiento de salida](performance.md#meetings-booked).

Las reuniones reservadas también se registran en la persona coincidente de Marketo Engage mediante [sincronización de actividades](integrations.md#configure-activity-sync-outbound-mapping).

## Prácticas recomendadas de flujo de trabajo saliente

* **Definir una meta específica.** El direccionamiento, la cadencia y los correos electrónicos se derivan del objetivo. Indique el resultado que desea que alcance el flujo de trabajo saliente.
* **Finalizar contenido de punto de contacto antes de la generación por posible cliente.** Compruebe qué piezas están fijas y cuáles son instrucciones de IA antes de generar borradores. Para perfeccionar los borradores existentes de varios posibles clientes, use **[!UICONTROL Reescribir]**.
* **Previsualizar cada punto de contacto de correo electrónico con algunos posibles clientes.** Compruebe los tokens, el texto de reserva y las secciones escritas por IA antes de añadir posibles clientes, incluidos los casos en los que faltan valores de campo o actividad.
* **Usar razonamiento como comprobación de calidad.** Si se enfatiza la señal incorrecta o falta una señal relevante, edite el correo electrónico o vuelva a escribir los borradores seleccionados con instrucciones más claras.
* **Hacer coincidir la herramienta de edición con el cambio.** Utilice ediciones directas para la redacción y el tono. Use **[!UICONTROL Generar con IA]** para reestructurar o reformular.
* **Aprobar solo lo que ha revisado.** Amplíe los puntos de contacto, lea el contenido y perfeccione lo que necesite antes de inscribirse.
* **Empiece con borradores marcados.** Select **[!UICONTROL Marcado para revisión]** y use cada **[!UICONTROL corrección sugerida]** para resolver problemas. Omita la revisión solo después de leer los borradores y decidir que son adecuados para enviarlos por escrito.

>[!MORELIKETHIS]
>
>* [Tareas](tasks.md)
>* [Centro de conocimientos](admin-settings.md#knowledge-center)
>* [Rendimiento de salida](performance.md)
