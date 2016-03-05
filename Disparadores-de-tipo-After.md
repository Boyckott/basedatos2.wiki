Los disparadores de tipo after normalmente sirven para hacer automatizaciones, se disponen después de probar una condición. 

1.-Crear las siguientes tablas 

create table REGISTRO ( 
ID_REG INTEGER,
NOMBRE VARCHAR2(40),
E_MAIL VARCHAR2(40),
EDAD INTEGER,
CONSTRAINT PK_ID_REG PRIMARY KEY (ID_REG));

CREATE TABLE REGISTRO_MAYORES(
ID_REGMAYOR INTEGER,
NOMBRE VARCHAR2(40),
E_MAIL VARCHAR(40),
EDAD INTEGER,
CONSTRAINT PK_ID_REGMAYOR PRIMARY KEY (ID_REGMAYOR));

CREATE TABLE REGISTRO_MENORES(
ID_REGMENOR INTEGER,
NOMBRE VARCHAR2(40),
E_MAIL VARCHAR(40),
EDAD INTEGER,
CONSTRAINT PK_ID_REGMENOR PRIMARY KEY (ID_REGMENOR));

2.-Crear un disparador que tenga la siguiente logica:

a)Al insertar un registro en la tabla 1 checar si la edad es mayor de 18, si es asi, insertar el registro en la tabla 1 y 2.

b)Al insertar un registro en la tabla 1 checar si la edad es menor de 18 si es asi, insertar el registro en la tabla 1 y 3

CREATE OR REPLACE TRIGGER RESPALDO_REGISTRO AFTER INSERT ON REGISTRO FOR EACH ROW 
BEGIN 
IF :NEW.EDAD >= 18 THEN 
  INSERT INTO registro_menores VALUES(:NEW.ID_REG, :NEW.NOMBRE, :NEW.E_MAIL, :NEW.EDAD);
  
  END IF;
  END;
  /

create or replace trigger respaldo_registro after insert on registro 
for each row
begin

if :new.edad <0 then
raise_application_error(-20001, 'EDAD INVALIDA');
else
if :new.edad >= 18 then
insert into registro_mayores values (:new.id_reg, :new.nombre, :new.email, :new.edad);
else
insert into registro_menores values (:new.id_reg, :new.nombre, :new.email, :new.edad);


end if;
end if;
end;
/

insert into registro values ('7','gera', 'gera@hotmail.com','-23');

select * from registro;
select * from registro_mayores;
select * from registro_menores;
/