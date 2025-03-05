## Part 3 - Configuration

### Tomcat 9

1. Create new Tomcat service 
```
CD C:\APEXOTA\tomcat9\bin
C:\APEXOTA\tomcat9\bin>service.bat install tomcat9
Installing the service 'tomcat9' ...
Using CATALINA_HOME:    "C:\APEXOTA\tomcat9"
Using CATALINA_BASE:    "C:\APEXOTA\tomcat9"
Using JAVA_HOME:        "C:\APEXOTA\jre17"
Using JRE_HOME:         "C:\APEXOTA\jre17"
Using JVM:              "C:\APEXOTA\jre17\bin\server\jvm.dll"
The service 'tomcat9' has been installed.
```

2. Modify or add the Connector block in Tomcat `server.xml` in `C:\APEXOTA\tomcat11`:
   - Uncomment the redirect port and change to:
    <pre>
    &lt;Connector protocol="AJP/1.3"
               address="<span class="bold-red">127.0.0.1</span>"
               port="8009"
               <span class="bold-red">secretRequired="false"</span>
               redirectPort="8443" /&gt;
    </pre>

   - Edit `server.xml` to add Context docBase for the APEX static file url alias:
    ```
        <Host name="localhost"  appBase="webapps" unpackWARs="true" autoDeploy="true">
        ...
          <Context docBase="C:/APEXOTA/apex/images/" path="/i/" />
        </Host>
    ```

3. Start tomcat9 services
```
C:\APEXOTA\tomcat9\bin>net start tomcat9
The Apache Tomcat 9.0 tomcat9 service is starting.
The Apache Tomcat 9.0 tomcat9 service was started successfully.
```

  - Open any browser to `http://localhost:8080/apex`
  - It will go to the landing page for using the first time.  Enter `FREEPDB1` in Oracle APEX box and click **Go**

![image](https://github.com/user-attachments/assets/fddaa039-061e-444a-90af-e35732988d9b)


4. In the login page, use this info to sign in

```
WORKSPACE = INTERNAL
USERNAME = admin
PASSWORD = Welcome!23
```
![image](https://github.com/user-attachments/assets/19bb8ae7-a599-467a-82d3-30e662fdf879)

- Make sure everything looks fine.  Then stop the Tomcat 9 service.

```
C:\APEXOTA\tomcat9\bin>net stop tomcat9
The Apache Tomcat 9.0 tomcat9 service is stopping.
The Apache Tomcat 9.0 tomcat9 service was stopped successfully.
```

- Remove or comment out the Context docBase in step 2. The static file serving will be handled by Apache in the next part.

### Configure Apache 2.4

- Create a new file `worker.conf` in `C:\APEXOTA\Apache24\conf`
    ```
    workers.tomcat_home=C:/APEXOTA/Tomcat9
    workers.java_home=C:/APEXOTA/JRE11
    worker.list=worker1
    
    worker.worker1.type=ajp13
    worker.worker1.host=127.0.0.1
    worker.worker1.port=8009
    ```

- Change `C:\APEXOTA\Apache24\conf\httpd.conf`
    ```txt
    ServerName xxx.yyy.zzz:80
    Define SRVROOT "C:/APEXOTA/Apache24"
    Listen 80
    LoadModule jk_module modules/mod_jk.so
    
    JkWorkersFile C:/APEXOTA/Apache24/conf/worker.conf
    JkLogFile     C:/APEXOTA/Apache24/logs/mod_jk.log
    JkOptions     +ForwardKeySize +ForwardURICompat -ForwardDirectories
    JkLogLevel    info
    JkLogStampFormat "[%a %b %d %H:%M:%S %Y]"
    
    JkMount  /apex/*  worker1
    
    Alias /i/ C:/APEXOTA/APEX/images/
    
    <Directory C:/APEXOTA/APEX/images>
        Options Indexes FollowSymLinks Includes ExecCGI
        Require all granted
    </Directory>
    ```

- Create Apache HTTP Windows Service.  Start Tomcat9 again and then Apache Server service
```
C:\APEXOTA\apache24\bin>httpd.exe -k install
Installing the 'Apache2.4' service
The 'Apache2.4' service is successfully installed.
Testing httpd.conf....
Errors reported here must be corrected before the service can be started.

C:\APEXOTA\apache24\bin>net start Tomcat9
The Apache Tomcat 9.0 tomcat9 service is starting.
The Apache Tomcat 9.0 tomcat9 service was started successfully.

C:\APEXOTA\apache24\bin>net start Apache2.4
The Apache2.4 service is starting.
The Apache2.4 service was started successfully.
```

- open URL `http://localhost/apex/` and you should able to log on the APEX internal workspace again. 

<hr/>

