### Install Docker CE

1. Update the apt package index:
    ```sh
    $ sudo apt-get update
    ```
    
2. Install packages to allow apt to use a repository over HTTPS:
    ```sh
    $ sudo apt-get install \
        apt-transport-https \
        ca-certificates \
        curl \
        software-properties-common
    ```
    
3. Add Docker’s official GPG key:
    ```sh
    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    ```
    
4. Use the following command to set up the stable repository.
    ```sh
    $ sudo add-apt-repository \
       "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
       $(lsb_release -cs) \
       stable"
    ```
5. Update the apt package index:
    ```sh
    $ sudo apt-get update
    ```

6. Install Docker CE:
    ```sh
    $ sudo apt-get install docker-ce
    ```
7. Add the current user to the docker group:
    ```sh
    $ sudo usermod -a -G docker $USER
    ```
    
8. Completely log out of your account and log back in

### Install postgres

9. Pull docker postgres:
    ```sh
    $ docker pull postgres
    ```
    
10. Run postgres:
    ```sh
    $ docker run --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=123 -d postgres
    ```

### Install PSQL client

11. Install psql client:
    ```sh
    $ sudo apt install postgresql-client
    ```
    
### Install Oracle JDK

12. Add Oracle’s PPA(Personal Package Archive) to your list of sources so that Ubuntu knows where to check for the updates. Use add-apt-repository command for that.
    ```sh
    $ sudo add-apt-repository ppa:webupd8team/java
    ```

13. Then update your package repository by issuing the following command. apt-get is a command-line tool for handling packages.
    ```sh
    $ sudo apt-get update
    ```

14. Then install Oracle JDK 8 using the following.
    ```sh
    sudo apt-get install oracle-java8-installer
    ```

15. Once it is installed successfully, check for the Java version.
    ```sh
    javac -version
    ```

16. If you have multiple Java packages installed on your machine, to check which version to use as the default type use the following command.
    ```sh
    sudo update-alternatives --config java
    ```
17. Install maven
    ```
    $ sudo apt install maven
    ```
    
18. Clone Adaptation
    ```sh
    $ git clone https://github.com/hhru/AdaptationProject adaptation
    $ cd adaptation/backend
    ```
19. Configure environment
    ```sh
    $ sudo nano /etc/environment
    ```
    then append
    ```
    JDBC_USER=postgres
    JDBC_PASSWORD=123
    JDBC_URL=jdbc:postgresql://localhost:5432/postgres?stringtype=unspecified

    OAUTH_URL=<SLACK>
    OAUTH_CLIENT_ID=<SLACK>
    OAUTH_CLIENT_SECRET=<SLACK>
    ```

20. Install adaptation
    ```sh
    $ mvn clean install
    ```

21. Make DB
    ```
    $ mvn flyway:migrate
    ```
    
### Enjoy