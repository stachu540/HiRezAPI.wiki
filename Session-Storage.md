# How To
In Default our session storage storing into memory. You will loose session keys if you shutdown the code.
if you wanna save your sessions there is `FileSessionStorage` class when saving your session keys in-file.

To adding you session storage you must define it inside the initialization class
```java
SmiteGame smite = SmiteAPI.of(Smite.XBOX).sessionStorage(new FileSesssionStorage(new File("sessions.txt"))).init("<dev-id>", "<auth-key>");
```

# Custom Session Storage
To Create your own Session Storage use `SessionStorage` interface