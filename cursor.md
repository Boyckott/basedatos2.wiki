CREATE TABLE PAISES(id_pais varchar2(4),
                    nombre varchar2(100),
                    habitantes integer,
                    idioma varchar2(40),
   constraint pk_id_pais primary key(id_pais));

insert into paises values('mx','Mexico',90000000,'español');
insert into paises values('usa','Estados Unidos',120000000,'ingles');
insert into paises values('jpa','Japon',8000000,'japones');
insert into paises values('bra','Brasil',2300000,'portugues');
insert into paises values('ger','Alemania',14000000,'aleman');

select * from paises;

DECLARE

   CURSOR CUR_PAISES IS SELECT * FROM PAISES;
total_habitantes integer;
BEGIN 
total_habitantes:=0;
FOR FILA IN CUR_PAISES LOOP
TOTAL_HABITANTES:=TOTAL_HABITANTES+FILA.HABITANTES;
DBMS_OUTPUT.PUT_LINE('NOMBRE:     '||FILA.NOMBRE||'HABITANTES:'||FILA.HABITANTES);
END LOOP; 
DBMS_OUTPUT.PUT_LINE('HABITANTES DE TODOS LOS PAISES:'||TOTAL_HABITANTES);
END;

 CREATE TABLE ESTUDIANTES(id_estudiante integer,
id_pais varchar2(4),
                    
                    carrera varchar2(100),
                    edad integer,
                    constraint pk_id_estudiante primary key(id_estudiante),
                    constraint fk_id_pais foreign key(id_pais) references PAISES(id_pais));   

select * from estudiantes;
 


insert into ESTUDIANTES values('mx',1,'Ing. Sistemas','21');
insert into ESTUDIANTES values('eu',2,'Administracion','19');
insert into ESTUDIANTES values('ger',3,'Ing. industrial','22');
insert into ESTUDIANTES values('bra',4,'Animacion','20');
insert into ESTUDIANTES values('mx',5,'Arquitectura','21');
insert into ESTUDIANTES values('jpn',6,'Ing. Sistemas','23');
insert into ESTUDIANTES values('bra',7,'Derecho','21');
