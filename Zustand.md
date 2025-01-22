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
import {create} from "zustand";

const useAuthStore = create((set) => ({ //Create store
    token: null, // assign variable
    setToken: (newToken) => set({ token: newToken}), //Function for update token
    clearToken: (newToken) => set({ token: newToken}), //For clear token
}))

export default useAuthStore
```

### Utilización de la Store:
Ahora utilizaremos la store creada para la gestión de estados de dicha variable, en nuestro caso el token de autentificación del usuario, para implementar la función de si esta logueado en la app o no. Simplemente tenemos que llamar a la función creada anteriormente para actualizar el token, o a la de borrar el token cuando sea necesario, os dejo un ejemplo de llamada del token:
```javascript
import useAuthStore from "../store/authStore.jsx";

export const token = () => useAuthStore((state) => state.token); //Access to token 
export const setToken = () => useAuthStore((state) => state.setToken); //Update token
export const clearToken = () => useAuthStore((state) => state.clearToken); //Delete token
```
Tenemos que crear funciones que llamen al store y así manejar el estado, yo las he puesto en hook personalizado para poder reutilizar las funciones, también podemos ponerla directamente en un componente y funcionaria igual.

### Accedemos al estado para usarlo:
Simplemente tenemos que llamara al las funciones del creadas anteriormente con el que actualizamos el estado para ver el actual.
```javascript
setToken(response.data) // Set data in zustand store
```

Y con esto ya sabríamos gestionar estados utilizando esta librería, como podemos apreciar es bastante sencilla y útil.