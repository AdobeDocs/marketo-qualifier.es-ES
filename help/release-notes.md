---
title: Notas de la versión de [!DNL Adobe Marketo Qualifier]
description: Descubra las novedades de [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 8%
---
# [!DNL Adobe Marketo Qualifier] notas de la versión

## Próxima versión

La fecha de publicación de estas actualizaciones está por determinar.

* Escriba correos electrónicos de punto de contacto en el nuevo editor mediante copia fija, secciones escritas por IA o ambas. Personalice los asuntos y los cuerpos con tokens de CRM y Marketo y texto de reserva, inserte el vínculo de reserva y previsualice el correo electrónico de un cliente potencial antes de añadir clientes potenciales. [Más información](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* Revise los borradores en la página Revisar puntos de contacto rediseñada. Vea qué clientes potenciales superaron todas las comprobaciones, se marcaron para su revisión o no se pudieron generar y compare las puntuaciones en cinco comprobaciones de calidad. Use comentarios específicos para corregir borradores, omitir la revisión cuando un borrador sea adecuado como escrito o volver a escribir borradores para los posibles clientes seleccionados. [Más información](outbound-workflows.md#review-and-refine-generated-emails).
* Las pestañas Información general de Flujos de trabajo salientes y Rendimiento saliente se abren con sus propios resultados y muestran los mismos números de clientes potenciales activos y reuniones reservadas para el mismo filtro y periodo de tiempo. Borre el filtro para ver toda la organización. Ordene la tabla Campañas en Rendimiento de salida por cualquier columna. [Más información](performance.md#overview-tab).

## Versión de noviembre de 2026

* Muestre los detalles del contacto vinculado de cada posible cliente en la lista de posibles clientes, filtre los posibles clientes por sus campos de contacto y cuenta y personalice los mensajes de correo electrónico con los tokens de contacto y cuenta. [Más información](prospects.md#show-contact-details-in-the-leads-list).
* Los prospectos de Select se generan de forma masiva al agregarlos a un flujo de trabajo saliente o aprobar sus correos electrónicos. Pulse Mayús y haga clic para seleccionar un rango al añadir posibles clientes. [Más información](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Las reuniones reservadas, los mensajes de correo electrónico de LinkedIn y las llamadas telefónicas de los flujos de trabajo salientes ahora aparecen como actividades en [!DNL Marketo Engage], por lo que los especialistas en marketing pueden utilizarlas en listas inteligentes, déclencheur e informes. [Más información](integrations.md#configure-activity-sync-outbound-mapping).
* Describa las cuentas de audiencia inteligente (Beta) con sus propios campos de cuenta de CRM, incluidos los campos personalizados y los valores de lista de selección de su organización, como Industria. [Más información](smart-audience.md#describe-and-preview-accounts).
* Busque miembros del equipo en la pestaña Correos electrónicos de Rendimiento de salida para encontrar rápidamente los resultados de correo electrónico de un representante. [Más información](performance.md#emails-tab).
* Los clientes potenciales ahora reservan reuniones en su propia página de reservas en [!DNL Adobe Marketo Qualifier], con las horas de apertura del calendario de Outlook o Google mostradas en su huso horario. Su enlace de reserva se agrega a los correos electrónicos de divulgación para usted, cada reserva se cuenta, incluidas las reservas de correos electrónicos reenviados, y las reuniones reservadas se enumeran en un solo lugar. [Más información](outbound-workflows.md#meeting-booking).
* Los campos CRM que se vinculan a otro registro, como Propietario, Creado por, Campaña y Cuenta principal, ahora muestran el nombre del registro en listas de clientes potenciales, en páginas de clientes potenciales y en la personalización de correo electrónico. Los administradores pueden hacer que los campos vinculados y los campos numéricos sean filtrables, de modo que los representantes puedan filtrar los posibles clientes por nombre, filtrar los contactos por los registros vinculados de su cuenta y filtrar por números como No. de Empleados. [Más información](prospects.md#filter-and-find-prospects).
* Envíe posibles clientes de [!DNL Marketo Engage] a [!DNL Marketo Qualifier] agregando el paso de flujo **[!UICONTROL Enviar a Marketo Qualifier]** a cualquier déclencheur o lote de Smart Campaign, sin credenciales de webhook o API que configurar. Se recomiendan a su propietario los posibles clientes que coincidan con un flujo de trabajo saliente para que los revisen. [Más información](marketing-highlights-setup.md).
* Describa a quién desea llegar en un lenguaje sencillo y conviértalo en filtros de contactos y posibles clientes de CRM, utilice todos los filtros de contactos y posibles clientes en los objetivos de flujo de trabajo saliente y obtenga una vista previa de los posibles clientes antes de guardar. [Más información](outbound-workflows.md#step-2-configure-targeting-filters).
* Filtre los posibles clientes por varios valores a la vez en campos de texto como Título del trabajo y Correo electrónico, con hasta cinco valores por filtro. [Más información](prospects.md#filter-and-find-prospects).
* Revise, edite y envíe respuestas de borrador de IA a respuestas de clientes potenciales directamente desde un flujo de trabajo saliente, o rechace borradores que no caben. [Más información](outbound-workflows.md#review-and-send-ai-draft-replies).
* Instale [!DNL Adobe Marketo Qualifier] en Salesforce o Microsoft Dynamics 365 y agregue clientes potenciales a flujos de trabajo salientes o campañas de Marketo desde las vistas de lista y las páginas de registro de Salesforce. [Más información](crm-plugin-setup.md).
* Empiece más rápido con la audiencia inteligente (Beta): un tutorial guiado, opciones de adición rápida al crear una audiencia y listas más claras con recuentos de registros, una columna Cuenta que permanece en la vista y puntuaciones codificadas por colores. [Más información](smart-audience.md).
* Encuentre y priorice las cuentas y los posibles clientes adecuados con Audiencia inteligente (Beta). Describa las cuentas que desea en un lenguaje sencillo, añada datos de CRM y señales de crecimiento, revise los posibles clientes puntuados y agréguelas a un flujo de trabajo saliente. [Más información](smart-audience.md).
* Filtre los contactos por campos de cuenta, junto con los campos de contacto y oportunidad, para encontrar los contactos adecuados y segmentar los flujos de trabajo salientes de forma más precisa. [Más información](prospects.md#filter-and-find-prospects).
* Los contactos muestran su cuenta asociada y su nombre de propietario, y la página de un cliente potencial ahora muestra 90 días de actividad de marketing, frente a los 30 anteriores. [Más información](prospects.md#review-prospect-details).

## 10-08-2026

Esta versión incluye:

* Reutilice un flujo de trabajo saliente o cambie los puntos de contacto de un flujo de trabajo en ejecución, duplíquelo y edite la copia. La copia comienza como borrador privado sin perspectivas y el flujo de trabajo original no cambia. [Más información](outbound-workflows.md#duplicate-an-outbound-workflow).
* Configure los flujos de trabajo salientes en un diseño compacto con navegación entre el objetivo, el objetivo, los puntos de contacto y la configuración. [Más información](outbound-workflows.md#create-an-outbound-workflow).
* Las solicitudes de borrado de exclusión en las respuestas de correo electrónico se reconocen automáticamente. El cliente potencial se marca como excluido y no se envían más puntos de contacto. [Más información](outbound-workflows.md#opt-out-requests-in-replies).
* Prepárese para reuniones con una sola información que combine investigación web y estudios de casos de clientes específicos de productos, con puntos de conversación clasificados por relevancia y fuentes identificadas. [Más información](prospects.md#generate-meeting-prep).
* Los correos electrónicos generados se contrastan con las directrices de calidad y se reescriben cuando es necesario antes de revisarlos. Aún puede revisar, editar y aprobar cada correo electrónico antes de enviarlo. [Más información](outbound-workflows.md#review-and-refine-generated-emails).

## 09-22-2026

Esta versión incluye:

* Vea [!DNL Marketo Sales Insights] y los datos agénticos en el complemento CRM incrustado y agregue clientes potenciales a [!DNL Marketo Qualifier]. [Más información](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Priorice los posibles clientes de CRM con las opciones más probables, mi lista de observación, actividad web, participación por correo electrónico y actividad de seminario web. [Más información](admin-settings.md#prioritize-leads-in-the-crm-plugin).
* Obtenga recomendaciones para los posibles clientes cuya actividad [!DNL Marketo] coincida con los criterios de segmentación de un flujo de trabajo saliente. El representante propietario revisa y aprueba los posibles clientes antes de la inscripción y la divulgación. [Más información](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights).
* Revise el contexto del cliente potencial y exporte la lista de clientes potenciales y vea los resúmenes de personas de IA en [!DNL Marketo Optimizer] instancias de Prime y Ultimate. [Más información](prospects.md#review-prospect-context-and-export-the-list).
* Revise y apruebe los correos electrónicos de clientes potenciales generados desde la cola de tareas y responda con sugerencias del agente durante un flujo de trabajo saliente. [Más información](tasks.md).

## 09-08-2026

Esta versión incluye:

* Establezca su propio estilo de dibujo de correo electrónico una vez en la configuración del perfil, y cada correo electrónico generado lo sigue. [Más información](profile-settings.md#email-drafting-context).
* Genere la preparación de la reunión personalizada o basada en objetivos desde la página de un posible cliente, en una nueva pestaña de investigación de la reunión. [Más información](prospects.md#generate-meeting-prep).
* Los administradores pueden asignar un flujo de trabajo saliente a un compañero de equipo y restablecer la configuración del flujo de trabajo a sus valores predeterminados. [Más información](outbound-workflows.md#create-an-outbound-workflow).
* Asigne campos personalizados al importar clientes potenciales desde un CSV y utilice esos valores en los correos electrónicos generados. [Más información](prospects.md#build-your-prospect-list).
* Los correos electrónicos generados utilizan cualquier dato de cliente potencial adicional que importe y pueden escribirse de forma nativa en el idioma del cliente potencial. [Más información](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Rendimiento saliente muestra la tasa de apertura y la tasa de clics de forma predeterminada, con un conmutador para los recuentos sin procesar y los prospectos totales en el nivel de organización. [Más información](performance.md).
* Las reglas de sincronización de CRM actualizan automáticamente el estado de CRM a medida que un cliente potencial avanza por un flujo de trabajo saliente. [Más información](admin-settings.md#configure-crm-sync-rules).
* Haga preguntas sobre el chat de IA en sus datos de [!DNL Marketo Qualifier], CRM, [!DNL Marketo] y [!DNL Marketo Optimizer]. [Más información](ai-assistant.md#ask-ai-chat-across-your-connected-data).

## 08-17-2026

[!DNL Marketo Qualifier] ya está disponible como una aplicación independiente. Admite [!DNL Marketo Engage] y [!DNL Marketo Optimizer].

Esta versión incluye:

* Priorización de clientes potenciales y cuentas con resúmenes de actividades generados por IA y puntuación basada en señales. [Más información](prospects.md#review-prospect-details) sobre los posibles clientes o [cuentas](accounts.md#account-insights).
* Flujos de trabajo salientes orientados a objetivos con cadencias propuestas por IA y correos electrónicos redactados. [Más información](outbound-workflows.md).
* Una cola de tareas unificada para llamadas telefónicas, LinkedIn InMails y revisiones de correo electrónico. [Más información](tasks.md).
* Reserva automática de reuniones mediante integración de calendario. [Más información](outbound-workflows.md#meeting-booking).
* Un centro de conocimientos para fundamentar el alcance de la IA en sus propios materiales de libro de estrategias. [Más información](admin-settings.md#knowledge-center).
* Chat de IA para preguntas en lenguaje natural basadas en los datos de su CRM, participación y centro de conocimiento. [Más información](ai-assistant.md).
* Informes de rendimiento de correo electrónico y reservas de reuniones. [Más información](performance.md).
* Complementos de explorador y correo electrónico para acceder a dentro de su CRM o Outlook. [Más información](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Compatibilidad con integraciones de Salesforce y Microsoft Dynamics 365. [Más información](integrations.md).
