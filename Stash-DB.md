The stash DB is responsable for storing messages (at least the linkt to it) and its metadata.

The SDB is designed to create a table for each new user, chat, or channel created.(Sharding)

Additionality each message incoming will be be separated from the DB and stored somewhere else for more security. The DB only holds the link to the file.

Example:

---

Each user, chat, or channel has its own shard

![Each user, chat, or channel has its own shard](https://user-images.githubusercontent.com/72736935/221205500-7ef86388-9a82-440d-9016-debb17948f4a.png)

---

Stashed information
![image](https://user-images.githubusercontent.com/72736935/221205943-ab827499-30f9-4f8d-a502-3302c7ba7a83.png)

---

Full stash

![image](https://user-images.githubusercontent.com/72736935/221206583-28bb7c03-d000-4594-807f-1cc7eba0e586.png)

