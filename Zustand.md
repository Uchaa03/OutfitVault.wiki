# Cómo usar Zustand en tu proyecto
Zustand es una **biblioteca** de manejo de estado ligera y fácil de usar, en esta creamos un almacén global para la gestión de estado de manera mucho más rápida y fácil que con `usecontext`, además de ser bastante potente. Ahora vamos a ver una explicación básica de la utilización de zustland.

### Inalando zustland:
Para instalarlo simplemente instalamos su paquete con npm install:
```shell
npm install zustand
```
### Creación de la Store:
Tenemos que definir nuestro almacén de estados para la gestión de estados que utilizaremos después para guardar esas variables que queremos ir cambiando de estado, en un almacén podemos almacenar diferente valores, pero también tenemos la opción de crear varios almacenes para las diferentes gestiones de nuestra aplicación, nosotros lo vamos a almacenar en la carpeta `store` ya que es un almacén.
Aquí dejo como ejemplo el utilizado para la gestión del Usuario en nuestro proyecto:
```javascript
import {create} from "zustand/react.js";

const useAuthStore = create((set) => ({ //Create store
    token: null, // assign variable
    setToken: (newToken) => set({ token: newToken}), //Function for update token
    clearToken: (newToken) => set({ token: newToken}), //For clear token
}))

export const setToken = useAuthStore((state) => state.setToken) //Create variable functions and export
export const clearToken = useAuthStore((state)=> state.clearToken)
```
Directamente he exportado las funcionalidades a usar en el componente para hacerlas inutilizables pero eso se puede hacer en el componente directamente, ya que las necesito tanto para login como registro.

### Utilización de la Store:
Ahora utilizaremos la store creada para la gestión de estados de dicha variable, en nuestro caso el token de autentificación del usuario, para implementar la función de si esta logueado en la app o no. Simplemente tenemos que llamar a la función creada anteriormente para actualizar el token, o a la de borrar el token cuando sea necesario, os dejo un ejemplo de llamada del token:
```javascript
setToken(response.data)
```
Le pasamos el dato y lo asignara al estado creado en el almacén.

### Accedemos al estado para usarlo:
Simplemente tenemos que llamara al state con el que actualizamos el estado para ver el actual.
```javascript
token = useAuthStore((state) => state.token); // Access to token
```
Yo lo voy a poner en el mismo sitio que las otras variables que llaman a funciones para reutilizar cuando me haga falta.

Y con esto ya sabríamos gestionar estados utilizando esta librería, como podemos apreciar es bastante sencilla y útil.