ESQUEMA ROL

{"rol":"nombre_rol",
 "collections" : [{"collection":"personas",
		"find":bool,
                "list":bool,
		"insert":bool,
		"update":bool,
		"delete":bool,
		"estado":bool},

		{"collection":"celulares",
		"find":bool,
                "list":bool,
		"insert":bool,
		"update":bool,
		"delete":bool,
		"active":bool},
]};

ESQUEMA USER:

user

{"_Id":1,"usuario":"juanperez1","contraseña":"x123","rol":administrador,"estado":true}

Marcos ver Update. .
Lucas Middleware (cuando logea guardamos los roles). 
Pablo Crear usuarios. 
Nahuel Crear Roles. 
Peco Modificar usuario. 
José modificar roles. 
Mariano Listar usuario filtrar estado. 
Joa Listar roles . 
Brayam Script base de datos
