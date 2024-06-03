Estructura de Directorios

La API de Peticiones de Canciones está organizada en una estructura de directorios clara y modular para facilitar el mantenimiento y la escalabilidad. A continuación, se describe la organización del paquete principal com.djpay.api y sus subpaquetes.
Paquete Principal

    com.djpay.api
        Contiene la clase principal de la aplicación ApiApplication.

Subpaquetes

    controller
        Contiene las clases que manejan las solicitudes HTTP y definen los endpoints de la API.
        PeticionController
        RolController
        UserController

    dto
        Contiene las clases Data Transfer Objects (DTO), que son utilizadas para transferir datos entre las capas de la aplicación.
        PeticionDTO
        RolDTO
        UserDTO

    persistence
        model
            Contiene las entidades JPA que representan las tablas de la base de datos.
            Peticion
            Rol (Enum)
            Roles
            Users
        repository
            Contiene los repositorios Spring Data JPA para acceder y manipular los datos en la base de datos.
            PeticionRepository
            UserRepository

    security
        config
            Contiene las configuraciones de seguridad, como las clases para la configuración de Spring Security.
        controllers
            Contiene los controladores relacionados con la autenticación y autorización de usuarios.
        jwt
            Contiene las clases relacionadas con el manejo de JSON Web Tokens (JWT) para la autenticación.
        model
            Contiene las entidades y modelos específicos para la seguridad, como los roles y permisos de usuario.
        services
            Contiene las clases de servicio relacionadas con la autenticación y gestión de usuarios.

    service
        Contiene las clases de servicio que implementan la lógica de negocio de la aplicación, como el manejo de peticiones de canciones y la gestión de usuarios y DJs.
        PeticionServiceI
        PeticionServiceImp
        RolServiceI
        RolServiceImp
        UserServiceI
        UserServiceImp

Clase Principal

    ApiApplication
        La clase de entrada principal de la aplicación, que contiene el método main para iniciar la aplicación Spring Boot.

    com.djpay.api
        controller
            PeticionController
            RolController
            UserController
        dto
            PeticionDTO
            RolDTO
            UserDTO
        persistence
            model
                Peticion
                Rol (Enum)
                Roles
                Users
            repository
                PeticionRepository
                UserRepository
        security
            config
                ...
            controllers
                ...
            jwt
                ...
            model
                ...
            services
                ...
        service
            PeticionServiceI
            PeticionServiceImp
            RolServiceI
            RolServiceImp
            UserServiceI
            UserServiceImp
        ApiApplication.java
