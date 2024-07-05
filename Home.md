Firebase Guia 1 

Introduccion 

Firebase es una plataforma de desarrollo de aplicaciones móviles y web creada por Google. Su objetivo es simplificar el desarrollo proporcionando herramientas y servicios integrados que permiten a los desarrolladores construir, mejorar y escalar sus aplicaciones de manera rápida y eficiente. 

Firebase es una plafatorma online de ejecucion mediante entornos de programacion como Ios, Android, Web, Unity y Flutter. 

Puedes acceder a sus herramientas desde su sitio web: [firebase.google.com](http://www.firebase.google.com/) 

Posee una cantidad de aplicaciones de Compilación, Ejecución y Analityics incluyendo un bot de inteligencia artificial denominado Gemini, el cual te ayudara en el proceso de integracion. 

Acerca de la compilación, son herramientas que ayudan en la ejecucion del sistema en tiempo real para asi lograr funciones deseadas en linea como por ejemplo las conexiones con el servidor y otros tipos de intercambio de datos dentro de la base de datos, mediante javascript, como asi tambien con el usuario asignando los correspondientes roles, como de tipo editor o simple visualizador. 

En Ejecucion podremos observar todos aquellos aspectos relacionados con   acciones de prioridad dentro del sistema, no asi influyendo en funciones directas del sistema sino asi de por ejemplo distribucion, ejecucion y optimizacion del sistema por fuera de el o intentando una comunicacion con un rol determinante de admin a usuario. 

Asi tambien en Analytics tomando un rol administrativo respecto a los datos recibidos entre el sitema y su interaccion en linea. 

Al aplicar lo resuelto en esta guia necesitaras tener conocimientos iniciales acerca de programación o la creacion de sistemas tanto web como android. 

 

 

Objetivo de esta guía: 

Gracias a esta guía utilizar Firebase como base de datos en tus proyectos,  como programador Web o Apps, tambien adquirir conocimiento si no eres programador del uso de Firebase en sistemas digitales será algo sencillo de aplicar. 

Capitulos 

Entorno, instalacion y Node.js 

Editor de codigo, paquetes y  

Node.Js 

Ruta de comandos 

Npm (npm.js), init, cd, docs, libreria 

Backend 

Firebase Analitycs 

Firebase Hosting 

Subdominio 

Dominio Personalizado 

Analytics 

Firebase Authentication 

Correo electronico y contraseña 

Google Auth 

Firebase Firestore Database 

Organizacion de datos en el orden siguiente: Coleccion, Documento, Campo y Objeto  

Firebase Storage 

Almacenamiento de recursos de tipo imagen, audio, video,  doc, pdf, etc 

Aplicacion de funciones  

Firebase URL-ID 

Sala-de-Chat 

Conexiones  

Google Search Console, Don Web 

Importaciones 

 

 

Aplicación 

Luego de realizar este curso podras haber adquirido los conocimientos necesarios para aplicar Firebase como base de datos en tu inicio de proyectos web y apps, orientado a ser una guia inicial para principiantes nivel 1 que no posean conocimientos acerca de Firebase o que si los posean y quieran interiorizar en el uso de la misma plataforma. 

Generando un proyecto 

Conectando Hosting 

Conexion con base de datos 

Authenticacion de usuarios 

Javascript 

Imports 

Aclaracion 

Al terminar esta guia tendras una gran cantidad de recursos para utilizar en tus Webs, no haremos enfasis en la utilizacion con Ios en esta Guia Inicial 

En cuanto al Código 

Si eres o no eres programador, mi objetivo será que puedas aplica firebase en tus proyectos desde 0 sin tener conocimientos previos o recursos que no se encuentren aclarados en esta guia. Aplicando Node.js, Javascript y Kotlin 

Python 

install  google-api-python-client 

Aplicacion 

 

 

 

 

 

 

 

 

 

 

 

 

 

Entorno e Instalacion 

Necesitaras contar con un equipo optimo para el funcionamiento de los framework y programas que utilizaremos como herramientas de esta guia. 

Entorno 

Preparar el entorno de ejecucion es muy importante a la hora de ejecutar el codigo, tendras que tener instalado los siguientes programas/recursos: 

Node.js 

Visual Studio Code,  Sublime Text o el editor/depurador de codigo de uso. 

 

Android Studio en cuanto si queremos desarrollar Apps Android 

El entorno de ejecucion de esta guia en cuanto a recursos se orienta al uso del Dashboard de Firebase, su utilizacion con Javascript en Visual Studio Code y en Android Studio para Apps 

 

Luego de incorporar los siguientes recursos o librerias y tener conocimientos previos en los siguientes lenguajes podremos de comenzar con la ejecucion y conexion de Firebase y sus funciones. 

Tambien requeriras de poseer los equipos necesarios para ejecutar los programas especificos como asi las instalaciones de paquetes o librerias 

Node.js (cmd) 

Visual Studio Code configuradoi 

HTML 

CSS 

Javascript 

Siguiendo esta secuencia de pasos siguiendo un proceso optimo, instalando correspondientemente y generando los recursos como archivos .html, .css y .js y conectandolos entre si en su importacion. 

Generaremos nuestro primer proyecto web para realizar las pruebas creando un index.html 

Es a destacar la instalacion de Node.js y Firebase desde “simbolo del sistema”. 

 

Mediante la instalacion de modulos de firebase podremos ejecutar una linea de comandos que activaran firebase para su ejecución. 

Primero necesitaremos ingresar a la pagina oficial de Node.Js y descargar su libreria1 

 

Lo recomendable es instalar la recomendada para la mayoria en este caso la 20.15.0 y no asi la ultima version de node como ejemplica con la v22.3.0 

Podra encontrar la guia de pasos necesaria para instalar firebase me 

Si observamos la documentacion de Firebase podremos ejecutar funciones node siguiendo el metodo de navegacion adecuado de la libreria npmjs como las siguientes: 

Install 

Instala los paquetes y sus dependencias definidos en el package.json. 

Version 

Imprime la versión actual de npm, de Node.js, y del proyecto si se especifica. 

Login 

Inicia sesión en el registro de npm, permitiendo publicar paquetes y acceder a los paquetes privados. 

Logout 

Cierra la sesión del usuario actual en el registro de npm. 

Cd 

Cambia el directorio de trabajo actual en la línea de comandos. 

Init 

Crea un nuevo archivo package.json para el proyecto. 

Deploy 

Despliega el contenido de tu proyecto Firebase a las distintas características de Firebase (por ejemplo, Firebase Hosting, Cloud Functions). 

- -only hosting 

Despliega solo los recursos de Firebase Hosting. 

 

Por enumerar algunas de las que utilizaremos proximamente en proyectos web. 

Luego de haber instalado las dependencias necesarias podremos comenzar a ejecutar firebase en nuestros proyectos web, si tenemos que determinar una funcion para iniciar el proyecto seria Firebase Hosting. 

Mediante esta funcion de compilacion alojaremos nuestra web en la nube y contaremos con un sub-dominio para ingresar desde cualquier navegador. Tanto en versiones de escritorio como en mobile. 

Crear nuestro proyecto en Firebase 

Iremos a nuestra consola en firebase y generaremos un nuevo proyecto 

 

Lo recomendable es configurar nuestro proyecto en donde los servicios cloud utilizados sean provenientes de proveedores cercanos a nuestra ubicacion, por ejemplo si eres de Argentina, sean cercanos a Buenos Aires. 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Servicios 

Para importar los servicios de Google necesitaras conectar tu repositorio o carpeta web con tu proyecto generado en Firebase 

    <script type="module" src="firebaseconect.js"></script> 

 

Es importante aclarar que el archivo firebaseconect.js debe ser creado dentro de la carpeta web del proyecto en nuestro disco, en donde debemos iniciar firebase teniendo en cuenta sus importaciones, por eso a continuacion citaremos las referencias a importar de firebase en nuestro firebaseconect.js 

Agruparemos tambien funcionas las cuales SI Admite la conexion con Node.Js 

1. @firebase/app 

2. @firebase/app-check 

3. @firebase/auth 

4. @firebase/base de datos 

5. @firebase/firestore 

6. @firebase/funciones 

7. @firebase/storage 

8. @firebase/vertexai-preview 

Teniendo en cuenta esto podemos configurar nuestro proyecto siguiendo la configuracion inicial que nos provee firebase desde su dashboard  

 

Haremos enfasis en las siguientes funciones a continuacion: 

@firebase/app import { initializeApp } /* Indispensable como importacion inicial */ 

@firebase/auth import {getAuth} 

@firebase/firestore import {getFirestore} 

@firebase/storage import {getStorage} 

 

 

 

 

 

Archivo firebaseconect.js  

Para un correcto funcionamiento de lo desarrollado en esta guia se recomienda un firebaseconect.js planteado con este metodo en donde importaremos las librerias con su get inicial, tambien es una buena costumbre luego de haber obtenido la totalidad de importaciones de un servicio determinado, volcarlas todas en el import de este firebaseconect.js y obviar las importaciones en singular para cada archivo JavaScript en donde aplicaremos las funciones requeridas. 

import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-app.js'; 

import { getFirestore } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-firestore.js'; 

import { getStorage } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-storage.js'; 

import { getAnalytics } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-analytics.js'; 

import { getAuth } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-auth.js'; 

 

const firebaseConfig = { 

    apiKey: "", 

    authDomain: "", 

    projectId: "", 

    storageBucket: "", 

    messagingSenderId: "", 

    appId: "", 

    measurementId: "" 

  }; 

 

const app = initializeApp(firebaseConfig); 

 

const db = getFirestore(app); 

const storage = getStorage(app); 

const analytics = getAnalytics(app); 

const auth = getAuth(app); 

 

export { db, storage, analytics, auth }; 

 

Es importante, si no funciona firebase importandolo directamente desde el disco podremos realizarlo, y me parecio la mejor opcion, desde la libreria de gstatic, intercambiando asi el from desde: 

 "[https://www.gstatic.com/firebasejs/10.9.0/firebase-SERVICE.js”](https://www.gstatic.com/firebasejs/10.9.0/firebase-SERVICE.js%E2%80%9D) 

Realizando esta practica puede ejecutar el mismo funcionamiento que importando desde su carpeta interesantemente generada en nuestro disco raiz, esto se debe a la practica de no importar el npm de firebase dentro de nuestra carpeta web. 

 

Haremos enfasis en las siguientes compilaciones a importar: 

firebase-app.js: Inicializará la conexion de nuestra web con el proyecto en firebase 

firebase-firestore.js: Ejecutaremos funciones cloud database de firestore en cuanto al envio de datos 

firebase-storage.js: Para realizar funciones de tipo archivo. 

firebase-auth.js: Firebase Authentication es una herramienta util en el servicio de ingreso de usuarios al sistema. 

Tambien encontraremos funciones internas de estas colecciones las cueles podremos inspeccionar en su correspondiente documentacion. 

Podemos identificar como tomamos los modulos de la libreria de firebase mediante gstatic.com/firebasejs/10.9.0/firebase-dependencias.js 

Tambien identificarlas en la libreria de gstatic.com + nombre del servicio de firebase en el caso de buscadores como Google asi como en la documentacion de firebase el cual podemos resaltar los siguientes aspectos. 

A continuacion podemos enumarar funciones correspondientes a la utilizacion de estos servicios de Firebase: 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Inicializar la App 

import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-app.js'; 

 

const firebaseConfig = { 

    apiKey: "", 

    authDomain: "", 

    projectId: "", 

    storageBucket: "", 

    messagingSenderId: "", 

    appId: "", 

    measurementId: "" 

  }; 

 

const app = initializeApp(firebaseConfig); 

 

 

 

Con su importacion inicial y luego inicializando el modulo ejecutaremos la conexion con Firebase de nuestro proyecto, esta funcion en particular solo contiene “initializeApp” como su unica importacion de funcion. 

Agregaremos en este espacio lo correspondiente a exportar los modulos luego de su importacion al final del codigo  

export { db, storage, analytics, auth }; 

 

 

 

 

 

 

 

 

 

 

 

 

Firestore Database 

Ejecutaremos funciones cloud database de firestore en cuanto al envio de datos. 

import { getFirestore, initializeFirestore, terminate, enableIndexedDbPersistence, enableMultiTabIndexedDbPersistence, clearIndexedDbPersistence, waitForPendingWrites, disableNetwork, enableNetwork, collection, doc, setDoc, updateDoc, deleteDoc, addDoc, getDoc, getDocs, collectionGroup, query, where, orderBy, limit, limitToLast, startAt, startAfter, endAt, endBefore, onSnapshot, snapshotEqual, refEqual, serverTimestamp, FieldPath, FieldValue, arrayUnion, arrayRemove, increment, Timestamp, GeoPoint, writeBatch, runTransaction } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-firestore.js'; 

 

 

/* firebase config */ 

 

const db = getFirestore(app); 

Descripción de las funciones: 

Haremos enfasis en las siguientes funciones de gran utilidad en nuestro codigo: 

getFirestore: Inicializa una instancia de Firestore. 

initializeFirestore: Inicializa una instancia de Firestore con configuraciones personalizadas. 

terminate: Termina la instancia de Firestore. 

enableIndexedDbPersistence: Habilita la persistencia de datos en IndexedDB. 

enableMultiTabIndexedDbPersistence: Habilita la persistencia de datos en múltiples pestañas. 

clearIndexedDbPersistence: Borra la persistencia de IndexedDB. 

waitForPendingWrites: Espera hasta que todas las escrituras pendientes se hayan completado. 

disableNetwork: Deshabilita la conexión de red para Firestore. 

enableNetwork: Habilita la conexión de red para Firestore. 

collection: Obtiene una referencia a una colección. 

doc: Obtiene una referencia a un documento. 

setDoc: Escribe o reemplaza un documento específico. 

updateDoc: Actualiza un documento específico. 

deleteDoc: Elimina un documento específico. 

addDoc: Agrega un documento a una colección. 

getDoc: Obtiene un documento específico. 

getDocs: Obtiene todos los documentos de una colección o consulta. 

collectionGroup: Obtiene una referencia a una colección de grupo. 

query: Crea una consulta sobre una colección. 

where: Agrega una condición a una consulta. 

orderBy: Ordena los documentos de una consulta. 

limit: Limita el número de documentos devueltos por una consulta. 

limitToLast: Limita el número de documentos devueltos por una consulta al final de los resultados. 

startAt: Establece el punto de inicio de una consulta. 

startAfter: Establece el punto de inicio de una consulta después de un valor específico. 

endAt: Establece el punto de finalización de una consulta. 

endBefore: Establece el punto de finalización de una consulta antes de un valor específico. 

onSnapshot: Escucha en tiempo real las actualizaciones de una consulta o documento. 

snapshotEqual: Compara dos instantáneas para ver si son iguales. 

refEqual: Compara dos referencias para ver si son iguales. 

serverTimestamp: Obtiene una marca de tiempo del servidor. 

FieldPath: Representa un campo en un documento. 

FieldValue: Representa un valor de campo que puede usarse en operaciones de Firestore. 

arrayUnion: Agrega elementos a una matriz en un documento. 

arrayRemove: Elimina elementos de una matriz en un documento. 

increment: Incrementa un valor numérico en un documento. 

Timestamp: Representa una marca de tiempo en Firestore. 

GeoPoint: Representa una coordenada geográfica en Firestore. 

writeBatch: Realiza varias operaciones de escritura en un lote. 

runTransaction: Ejecuta una transacción en Firestore. 

 

Aunque muy rara vez agruparemos todas las funciones de firestore en una sola importacion, si es una realidad que varias importaciones al mismo tiempo resultan en un codigo amplio en cuanto a funcionalidades, se pueden destacar las funciones en el orden anterior mencionado como de realizacion en primer lugar para su correcto funcionamiento. 

 

 

 

 

 

 

 

 

 

 

 

Firebase Storage 

import { getStorage, ref, uploadBytes, uploadBytesResumable, uploadString, getDownloadURL, listAll, list, getMetadata, updateMetadata, deleteObject, getBlob, getBytes, TaskEvent, TaskState, StorageError } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-storage.js'; 

 

const storage = getStorage(app); 

 

Descripción de las funciones: 

getStorage: Inicializa una instancia de Firebase Storage. 

ref: Crea una referencia a una ubicación en el almacenamiento. 

uploadBytes: Sube datos como un archivo binario a la ubicación referenciada. 

uploadBytesResumable: Sube datos de manera resumible, permitiendo controlar el progreso. 

uploadString: Sube datos como una cadena a la ubicación referenciada. 

getDownloadURL: Obtiene la URL de descarga de un archivo en la ubicación referenciada. 

listAll: Lista todos los elementos (archivos y subcarpetas) en la ubicación referenciada. 

list: Lista elementos en la ubicación referenciada con un límite máximo de resultados. 

getMetadata: Obtiene los metadatos de un archivo en la ubicación referenciada. 

updateMetadata: Actualiza los metadatos de un archivo en la ubicación referenciada. 

deleteObject: Elimina un archivo en la ubicación referenciada. 

getBlob: Descarga un archivo como un Blob en la ubicación referenciada. 

getBytes: Descarga un archivo como bytes en la ubicación referenciada. 

TaskEvent: Constantes que representan los eventos de carga. 

TaskState: Constantes que representan el estado de la tarea de carga. 

StorageError: Clase que representa un error de almacenamiento. 

 

 

 

 

 

 

 

 

 

 

Firebase Authentication 

 

import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, signInWithPopup, signInWithRedirect, signInAnonymously, onAuthStateChanged, signOut, sendPasswordResetEmail, updatePassword, updateProfile, updateEmail, updatePhoneNumber, deleteUser, reauthenticateWithCredential, linkWithCredential, unlink, getIdToken, getIdTokenResult, verifyIdToken, useDeviceLanguage, sendSignInLinkToEmail, isSignInWithEmailLink, signInWithEmailLink, applyActionCode, checkActionCode, confirmPasswordReset, verifyPasswordResetCode, setPersistence, browserSessionPersistence, browserLocalPersistence, inMemoryPersistence, connectAuthEmulator, AuthError, OAuthProvider, GoogleAuthProvider, FacebookAuthProvider, TwitterAuthProvider, GithubAuthProvider, EmailAuthProvider, PhoneAuthProvider, RecaptchaVerifier, ConfirmationResult, ActionCodeURL } from 'https://www.gstatic.com/firebasejs/10.9.0/firebase-auth.js'; 

 

const auth = getAuth(app); 

 

Descripción de las funciones: 

getAuth: Inicializa una instancia del servicio de autenticación. 

createUserWithEmailAndPassword: Crea un nuevo usuario con correo electrónico y contraseña. 

signInWithEmailAndPassword: Inicia sesión con correo electrónico y contraseña. 

signInWithPopup: Inicia sesión con un proveedor utilizando una ventana emergente. 

signInWithRedirect: Inicia sesión con un proveedor utilizando una redirección. 

signInAnonymously: Inicia sesión de forma anónima. 

onAuthStateChanged: Escucha los cambios en el estado de autenticación del usuario. 

signOut: Cierra la sesión del usuario actual. 

sendPasswordResetEmail: Envía un correo electrónico para restablecer la contraseña. 

updatePassword: Actualiza la contraseña del usuario actual. 

updateProfile: Actualiza el perfil del usuario actual. 

updateEmail: Actualiza el correo electrónico del usuario actual. 

updatePhoneNumber: Actualiza el número de teléfono del usuario actual. 

deleteUser: Elimina la cuenta del usuario actual. 

reauthenticateWithCredential: Vuelve a autenticar al usuario con sus credenciales. 

linkWithCredential: Vincula un proveedor de credenciales con el usuario actual. 

unlink: Desvincula un proveedor de credenciales del usuario actual. 

getIdToken: Obtiene el token de identificación del usuario actual. 

getIdTokenResult: Obtiene el resultado del token de identificación del usuario actual. 

verifyIdToken: Verifica el token de identificación del usuario. 

useDeviceLanguage: Establece el idioma de la aplicación en el idioma del dispositivo. 

sendSignInLinkToEmail: Envía un enlace de inicio de sesión al correo electrónico. 

isSignInWithEmailLink: Verifica si un enlace es un enlace de inicio de sesión por correo electrónico. 

signInWithEmailLink: Inicia sesión con un enlace de inicio de sesión por correo electrónico. 

applyActionCode: Aplica un código de acción enviado al correo electrónico. 

checkActionCode: Verifica un código de acción. 

confirmPasswordReset: Confirma el restablecimiento de la contraseña. 

verifyPasswordResetCode: Verifica un código de restablecimiento de contraseña. 

setPersistence: Establece la persistencia de la autenticación. 

browserSessionPersistence: Persistencia de sesión en el navegador. 

browserLocalPersistence: Persistencia local en el navegador. 

inMemoryPersistence: Persistencia en memoria. 

connectAuthEmulator: Conecta al emulador de autenticación. 

AuthError: Clase que representa un error de autenticación. 

OAuthProvider: Proveedor de autenticación OAuth genérico. 

GoogleAuthProvider: Proveedor de autenticación de Google. 

FacebookAuthProvider: Proveedor de autenticación de Facebook. 

TwitterAuthProvider: Proveedor de autenticación de Twitter. 

GithubAuthProvider: Proveedor de autenticación de GitHub. 

EmailAuthProvider: Proveedor de autenticación por correo electrónico. 

PhoneAuthProvider: Proveedor de autenticación por teléfono. 

RecaptchaVerifier: Verificador de reCAPTCHA. 

ConfirmationResult: Resultado de la confirmación de autenticación por teléfono. 

ActionCodeURL: Clase para manejar URLs de códigos de acción. 

 

Podemos agregar nuevamente al terminar con nuestras importaciones la exportacion de las mismas en nuestro proyecto web mediante el siguiente algoritmo luego de agregar las constantes: 

 

Para simplificar como final de codigo conveniente teniendo en cuenta que hemos agregado la totalidad de las 4 importaciones  

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Constantes y Exportaciones 

 

/* firebase config */ 

const db = getFirestore(app); 

const storage = getStorage(app); 

const analytics = getAnalytics(app); 

const auth = getAuth(app); 

 

export { app, db, storage, analytics, auth }; 

 

Agregaremos una especificacion para cada exportación viendolo desde otro punto de vista no programatico: 

 

export {app};  

Exportas la instancia de la aplicación inicializada con Firebase, app, que contiene la configuración y es la base para obtener otros servicios. 

export {db};  

Exportas la instancia de Firestore, db, que te permite interactuar con la base de datos Firestore. 

export {storage};  

Exportas la instancia de Storage, que te permite interactuar con Firebase Storage para manejar archivos y datos binarios. 

export {analytics};  

Exportas la instancia de Analytics, analytics, que te permite realizar seguimientos y análisis de eventos en tu aplicación. 

export {auth};  

Exportas la instancia de Auth, auth, que te permite gestionar la autenticación de usuarios en tu aplicación. 

 

 

 

 

 

 

 

 

 

 

 

Aplicacion 

Realizaremos unas funciones iniciales, asi ejecutaremos correspondientemente los servicios propuestos a revisar en esta guia, Firestore Database, Firebase Storage, Firebase Authentication y Firebase-URL-ID 

Firestore Database 

Realizaremos una aplicacion la cual envie datos desde un formulario hacia la base de datos y para exponerlos asi en una lista la cual reciba destos datos desde firebase. 

Configuracion Inicial: 

import { initializeApp } from "https://www.gstatic.com/firebasejs/10.9.0/firebase-app.js"; 

import { getFirestore, collection, addDoc } from "https://www.gstatic.com/firebasejs/10.9.0/firebase-firestore.js"; 

 

const firebaseConfig = { 

  apiKey: , 

  authDomain: , 

  projectId: , 

  storageBucket: , 

  messagingSenderId: , 

  appId: , 

  measurementId: 

}; 

 

const app = initializeApp(firebaseConfig); 

const firestore = getFirestore(app); 

const formulario = document.getElementById("formulario"); 

const inputX = document.getElementById("X"); 

 

Funcion 1:  

Enviar los datos a firestore 

formulario.addEventListener("submit", async function (event) { 

 

  event.preventDefault(); 

 

  const X = inputX.value; 

 

  try { 

await addDoc(collection(firestore, "Z"), { 

 

      Y: X 

    }); 

  } catch (error) { 

    console.error("Error al agregar datos", error); 

  } 

}); 

Funcion 2: 

Recibir los datos de Firestore en una lista 

async function mostrarDatos() { 

  listDiv.innerHTML = ''; // Limpiar el contenido actual del div 

 

  try { 

      const querySnapshot = await getDocs(collection(firestore, "Z")); 

      querySnapshot.forEach((doc) => { 

          const dato = doc.data().Y; 

          listDiv.innerHTML += ` 

              <div>${dato}</div> 

          `; 

      }); 

  } catch (error) { 

      console.error("Error al obtener datos", error); 

  } 

} 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Storage 

Realizaremos una aplicacion la cual envie una imagen con datos hacia la base de datos conectando storage con firestore database generando asi una imagen alojada en storage para asi identificar el id de esta imagen con firestore database y recibir a este documento en una lista con la imagen y los datos de tipo texto asociados a esta carga de documentos desde un formulario el cual en el caso de web puede incorporar un archivo de tipo imagen desde la biblioteca del equipo el cual ha ingresado a la web, tanto si es desde el movil o desde una pc o notebook. 

Tambien realizaremos una vista de la carga de archivos .doc o .pdf en el caso de documentos para alojar tambien asi en Storage 

Firabase Authenticacion 

Realizaremos una aplicacion la cual el usuario ingrese con alguno de los metodos propuestos en su lista y haremos pequeño vistazo en deatlle de cada tipo de ingreso. 

Firebase URL-ID 

Realizaremos una aplicacion la cual podamos ingresar una variable en la url para poder asi visualizar un documento seleccionado en particular de una lista 

Conexiones con otras plataformas 

Es una buena idea aplicar mas de una herramienta a la vez si queremos sacar el maximo partido de internet o suena bien escucharlo, aunque no siempre es así intentaremos sacar provecho a las funcionalidades que nos brindan estas herramientas si queremos vender un buen producto digital. 

Proveedores de dominio: Don Web, GoDaddy 

Si hemos aplicado Firebase Hosting en nuestro sitio web te habras dado cuenta del subdominio que nos brinda, este tiene una peculiaridad que es .web.app, pero si en cambio quieres un dominio personalizado como por ejemplo .com, tendras que requerir de un proveedor de dominio , una conexion desde firebase hosting es muy sencilla y requerira de muy pocos pasos si posees conocimientos acerca de los dashboards de este estilo los cuales habra que hacer modificaciones en su correspondiente Zona DNS el cual nos posibilitará generar y editar tipos de registros de conexión 

 

Este boton se encuentra en Firebase Hosting, con el podras asociar un dominio obtenido desde un proveedor de dominio al proyecto. 

Luego de hacer click se visualizará  

Google Search Console - Posicionamiento en buscadores 

 

Esta aplicacion de Google nos permitira posicionar nuestra web en su propio buscador, tambien permitiendo acceder al dashboard de la funcion con sus correspontentes herramientas de medicion de datos y demas opciones interesantes.    

Nos solicita al principio ingresar el dominio de nuestra web e incorporar en el dashboard un registro text, especificamente en la zona DNS, google-site-verification=id (id como variable) a ingresar en nuestro proveedor de dominio.  

Dentro de su dashboard podremos realizar funciones como inspeccionar URL’s de nuestra web, visualizar el rendimiento e indexar paginas armando sitemaps. 

Y recibir una devolucion de la calidad de experiencia de los usuarios dentro de nuestro proyecto web. 

 

 

Footer 

Tipografias utilizadas: Aptos 12 y Consolas White Visual Studio Code Theme