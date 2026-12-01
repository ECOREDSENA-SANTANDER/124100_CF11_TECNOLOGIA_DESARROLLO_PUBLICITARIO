<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: require('@/assets/actividad/imagen5.png'),
      barajarPreguntas: true,
      textos: [
        {
          id: 1,
          texto:
            'El [respuesta] personal es una herramienta que permite proyectar ingresos y egresos para mantener la estabilidad económica.',
          respuesta: 'presupuesto',
        },
        {
          id: 2,
          texto:
            'La constancia en el cumplimiento del presupuesto refleja un alto nivel de [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 3,
          texto:
            'Ahorrar no es lo que sobra, sino lo que se [respuesta] guardar antes de gastar.',
          respuesta: 'planifica',
        },
        {
          id: 4,
          texto:
            'Un gasto innecesario que puede eliminarse sin afectar la calidad de vida básica se denomina gasto [respuesta].',
          respuesta: 'discrecional',
        },
        {
          id: 5,
          texto:
            'La cultura del ahorro promueve el uso responsable de los [respuesta] disponibles.',
          respuesta: 'recursos',
        },
        {
          id: 6,
          texto:
            'El estado de [respuesta] personales permite analizar la relación entre ingresos y egresos en un periodo determinado.',
          respuesta: 'resultados',
        },
        {
          id: 7,
          texto:
            'Cuando los ingresos son mayores que los egresos se generan una [respuesta] que puede destinarse al ahorro.',
          respuesta: 'utilidad',
        },
        {
          id: 8,
          texto:
            'Uno de los beneficios de ejecutar un presupuesto es la reducción del [respuesta] financiero.',
          respuesta: 'estrés',
        },
        {
          id: 9,
          texto:
            'Evitar gastos impulsivos y mantener límites presupuestales refleja [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 10,
          texto:
            'Contar con un fondo de [respuesta] permite enfrentar gastos inesperados sin afectar el presupuesto.',
          respuesta: 'emergencia',
        },
      ],
    },
    cuestionario: {
      tema: 'Artefinalizado de piezas gráficas',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de los procedimientos técnicos para preparar piezas gráficas destinadas a impresión.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto: '¿Cuál es la finalidad del artefinalizado?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Definir el público objetivo de la campaña.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Preparar la pieza para su reproducción en el medio previsto.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Seleccionar el concepto creativo inicial.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Establecer el presupuesto publicitario.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            'Una fotografía en RGB se destinará a impresión en cuatricromía. ¿Qué ajuste corresponde?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Convertirla a escala de grises.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Mantenerla en modo RGB.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Convertirla a color indexado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Convertirla al modo CMYK.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            '¿Qué efecto puede producir la sobreimpresión de dos objetos de distinto color?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Una mezcla de las tintas superpuestas.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'La eliminación del color del fondo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La ampliación del área de sangrado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La conversión de los objetos en vectores.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            'Un logotipo debe conservar su color sin mezclarse con el fondo. ¿Qué técnica se debe aplicar?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Sobreimpresión.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Remuestreo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Reserva.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Troquelado.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'En una prueba impresa aparecen espacios blancos entre dos colores por falta de registro. ¿Qué técnica reduce este defecto?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Barnizado UV.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Conversión a contornos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Enfoque suavizado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Reventado o trapping.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            '¿Qué función cumplen las guías de registro durante la impresión?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Determinar el tamaño de las fuentes.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Facilitar la alineación de las separaciones de color.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Definir la textura del papel.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Delimitar las zonas de barniz.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Antes de aplicar el reventado a un texto en Illustrator, ¿qué se debe hacer?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Guardar el texto como fotografía.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Cambiar el texto a modo RGB.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Convertir el texto en contornos.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Aplicar un filtro de desenfoque.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Una tarjeta requiere un acabado brillante exclusivamente en el logotipo. ¿Qué tratamiento corresponde?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Barniz UV localizado.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Sangrado perimetral.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Conversión a Color Lab.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Remuestreo de imágenes.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto: '¿Qué debe contener el archivo independiente de reserva UV?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Las fotografías excluidas del barniz.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Los elementos que recibirán el barniz.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Las fuentes de todo el proyecto.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Las líneas de doblado del empaque.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            '¿Cómo se configura la muestra destinada a identificar el barniz UV?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Como mezcla de cuatro tintas al 25 %.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Como degradado de colores RGB.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Como muestra de color con transparencia.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Como tinta plana con un color al 100 %, sin mezclas.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'Un volante tendrá un fondo impreso hasta el borde. ¿Cómo se evita que queden franjas blancas al cortarlo?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Extender el fondo hasta el límite del sangrado.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Reducir el fondo respecto a la línea de corte.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Aumentar el margen interior del texto.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Ubicar el fondo dentro del formato final.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            '¿Qué medida de sangrado es habitual en trabajos impresos sin troquelado?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Entre 15 y 20 mm.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Entre 20 y 25 mm.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Entre 2 y 3 mm.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Entre 30 y 40 mm.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            '¿Qué rango de sangrado suele utilizarse en trabajos que requieren troquelado?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Entre 1 y 2 mm.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Entre 5 y 10 mm.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Entre 20 y 30 mm.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Entre 35 y 40 mm.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            '¿Qué resolución se propone en el componente como óptima para preparar imágenes de impresión?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '300 ppp.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: '<em>72 ppp.</em>',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '96 ppp.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '150 ppp.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            'Al aumentar la resolución con la opción Remuestrear activada y conservar el tamaño físico, ¿qué puede ocurrir?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Se eliminan las separaciones CMYK.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Se convierten las fuentes en contornos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Se reduce automáticamente el sangrado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Aumenta la cantidad de píxeles del archivo.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            '¿Qué canal del modo Color Lab se trabaja para realzar los detalles mediante enfoque suavizado?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cian.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Magenta.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Luminosidad.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Negro.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Una pieza debe conservar su tipografía al abrirse en otro equipo. ¿Qué acción se recomienda tras aprobar el texto?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Convertir los textos en contornos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Cambiar los textos a modo RGB.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Aplicar sangrado a los caracteres.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Modificar el registro de las tintas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto: 'En un empaque, ¿qué función cumple el troquel?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '<em>Determinar la resolución de las fotografías.</em>',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Establecer la mezcla de tintas del fondo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Identificar las zonas de enfoque suavizado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '<em>Definir el patrón de corte de la pieza.</em>',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            '¿Qué formato recomienda el componente para entregar una pieza lista para impresión?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'GIF.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'TXT.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'PDF.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'MP3.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'La imprenta solicita el archivo fuente junto con sus imágenes y tipografías. ¿Qué opción de Illustrator facilita la entrega?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Texto – Crear contornos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Archivo – Empaquetar.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Imagen – Tamaño de imagen.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Buscatrazos – Reventar.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del artefinalizado.',
          mensaje_incorrecto:
            'Repase los contenidos del artefinalizado para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Continúe aplicando sus conocimientos en la preparación de artes finales.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Repase los contenidos del componente e intente nuevamente.',
    },
  }),
}
</script>
