= Empty a table = 

== Disable referencing FK to to table to be emptied ==

[https://www.endpoint.com/blog/2012/10/25/postgres-system-triggers-error Overview]

<pre>

CREATE TABLE referenced (id INTEGER PRIMARY KEY);
INSERT INTO referenced (id) VALUES(1);
INSERT INTO referenced (id) VALUES(2);

SELECT * FROM referenced;

CREATE TABLE referencing (
	id INTEGER PRIMARY KEY,
	external_id INTEGER,
	CONSTRAINT fk FOREIGN KEY(external_id)
		REFERENCES referenced(id)
);

INSERT INTO referencing (id, external_id) VALUES (1,1);
INSERT INTO referencing (id, external_id) VALUES (2,2);

SELECT * FROM referencing;

TRUNCATE TABLE referenced; // cannot truncate a table referenced in a foreign key constraint
DELETE FROM referenced; // ERROR:  update or delete on table "referenced" violates foreign key constraint "fk" on table "referencing"

\c database postgres
ALTER TABLE referencing DISABLE TRIGGER ALL;

\c database user
DELETE FROM referenced; // ERROR:  update or delete on table "referenced" violates foreign key constraint "fk" on table "referencing"

\c database postgres
ALTER TABLE referencing ENABLE TRIGGER ALL;

\c database user
SELECT * FROM referencing;
</pre>


Alternative (all tables!)
<pre>

\c database user
SET session_replication_role = 'replica'; // ERROR:  permission denied to set parameter "session_replication_role"

\c database postgres
SET session_replication_role = 'replica'; // ERROR:  permission denied to set parameter "session_replication_role"

\c database user
DELETE FROM referenced;

\c database postgres
SET session_replication_role = 'origin';
</pre>


