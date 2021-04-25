#  Integrantes del grupo
### Daniel Calderon Diaz
### Stacey Nerdrick Carvajal
### Daniel Villatoro Cantarero

# Introducción
Este es un breve trabajo en el cual se lleva a cabo el desarrollo de una API en Express y NodeJs para consumir datos
de una base de datos PostgreSql en ambiente Linux.

# Instalación 
1. Debemos instalar PostgreSql con el siguiente comando en la terminal de Linux:
`apt-get install postgresql`
2. Debemos instalar NodeJs con el siguiente comando en la terminal de Linux:
`sudo apt install nodejs` 
3. Se debe instalar Express con el siguiente comando:
`npm install express --save`

# Esquema de base de datos

```CREATE DATABASE "TEC"
  WITH OWNER = postgres
       ENCODING = 'UTF8'
       TABLESPACE = pg_default
       LC_COLLATE = 'es_CR.UTF-8'
       LC_CTYPE = 'es_CR.UTF-8'
       CONNECTION LIMIT = -1;
GRANT ALL ON DATABASE "TEC" TO postgres;
GRANT ALL ON DATABASE "TEC" TO public;



CREATE SCHEMA public
  AUTHORIZATION postgres;
GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
COMMENT ON SCHEMA public
  IS 'standard public schema';


CREATE TABLE public.carrera
(
  "idCarrera" smallint NOT NULL,
  carrera text, 
  CONSTRAINT "idCarrera" PRIMARY KEY ("idCarrera")
)
WITH (
  OIDS=FALSE
);
ALTER TABLE public.carrera
   OWNER TO postgres;


CREATE TABLE public.estudiantes
(
  "idEstudiante" smallint NOT NULL,
   nombre text,
   apellidos text,
   "fechaNacimiento" date,
   telefono text,
   "correoElectronico" text,
   CONSTRAINT "idEstudiante" PRIMARY KEY ("idEstudiante")
 ) 
 WITH ( 
   OIDS=FALSE 
 ); 
 ALTER TABLE public.estudiantes 
   OWNER TO postgres; 



 CREATE TABLE public."citaMatricula" 
 ( 
   "idCita" smallint NOT NULL, 
   "idEstudiante" smallint, 
   "idCarrera" smallint, 
   cita timestamp without time zone, 
   "tiempoSesion" time without time zone, 
   CONSTRAINT "idCita" PRIMARY KEY ("idCita"), 
   CONSTRAINT "idCarrera" FOREIGN KEY ("idCarrera") 
       REFERENCES public.carrera ("idCarrera") MATCH SIMPLE 
       ON UPDATE NO ACTION ON DELETE NO ACTION 
 ) 
 WITH ( 
   OIDS=FALSE 
 ); 
 ALTER TABLE public."citaMatricula" 
   OWNER TO postgres; 
 GRANT ALL ON TABLE public."citaMatricula" TO postgres; 
 GRANT ALL ON TABLE public."citaMatricula" TO public; 


 CREATE INDEX "fki_idCarrera" 
   ON public."citaMatricula" 
   USING btree 
   ("idCarrera"); 


 CREATE INDEX "fki_idEstudiante" 
   ON public."citaMatricula" 
   USING btree 
   ("idEstudiante");
```

# Pruebas CURL
```
Insert
Carrera: curl -d '{"idCarrera":'1',"carrera":"Ingenieria en Computacion"}' -H "Content-Type: application/json" -X POST http://localhost:5000/Carreras
Estudiante: curl -d '{"idEstudiante":'1',"nombre":"Daniel","apellidos":"Calderon","fechaNacimiento":"2000-01-06","telefono":"6196-0524","correoElectronico":"danieldiaz@estudiantec.cr"}' -H "Content-Type: application/json" -X POST http://localhost:5000/Estudiantes
Cita: curl -d '{"idCita":'1',"idEstudiante":"1","idCarrera":"1","cita":"2004-10-19 10:23:54","tiempoSesion":"04:05:06"}' -H "Content-Type: application/json" -X POST http://localhost:5000/Citas

Update
curl -d '{"idCita":'1',"idEstudiante":"1","idCarrera":"1","cita":"2004-10-19 10:23:54","tiempoSesion":"04:05:06"}' -H "Content-Type: application/json" -X POST http://localhost:5000/CitasUpdate


Delete
curl -d '{"idCita":'1'}' -H "Content-Type: application/json" -X POST http://localhost:5000/CitasDelete

Select
curl  http://localhost:5000/GetEstudiante
```




