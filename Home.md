Welcome to the LifeCycle wiki!

server

curl --data "id=14&latitude=51.509&longitude=-0.067" http://127.0.0.1:3000/return_bike

curl --data "id=14" http://127.0.0.1:3000/book_bike

paypal

bezsennosc42@gmail.com

abcdef123



db

```
-- Table: bike

-- DROP TABLE bike;

CREATE TABLE bike
(
  id serial NOT NULL,
  owner_fk serial NOT NULL,
  location point,
  available boolean,
  code character varying,
  CONSTRAINT bike_pkey PRIMARY KEY (id),
  CONSTRAINT userfk FOREIGN KEY (owner_fk)
      REFERENCES "user" (id) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)
WITH (
  OIDS=FALSE
);
ALTER TABLE bike
  OWNER TO postgres;
```
```
-- Table: picture

-- DROP TABLE picture;

CREATE TABLE picture
(
  id serial NOT NULL,
  bike_fk serial NOT NULL,
  url character varying,
  CONSTRAINT picture_pkey PRIMARY KEY (id),
  CONSTRAINT bikefk FOREIGN KEY (bike_fk)
      REFERENCES bike (id) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)
WITH (
  OIDS=FALSE
);
ALTER TABLE picture
  OWNER TO postgres;
```
```
-- Table: rating

-- DROP TABLE rating;

CREATE TABLE rating
(
  id integer NOT NULL DEFAULT nextval('ratings_id_seq'::regclass),
  user_fk integer NOT NULL DEFAULT nextval('ratings_user_fk_seq'::regclass),
  rating integer NOT NULL,
  CONSTRAINT ratings_pkey PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE rating
  OWNER TO postgres;
```
```
-- Table: "user"

-- DROP TABLE "user";

CREATE TABLE "user"
(
  id serial NOT NULL,
  name character varying NOT NULL,
  login character varying NOT NULL,
  photourl character varying,
  CONSTRAINT user_pkey PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE "user"
  OWNER TO postgres;
```