# Setup OS (Ubuntu 20.04 LTS)

1. Create root password
    ```bash
    sudo passwd root
    ```

1. Install last drivers
    ```bash
    sudo apt-get update
    sudo apt-get upgrade
    sudo ubuntu-drivers autoinstall
    sudo reboot
    ```

1. Enable remote access via SSH
    ```bash
    sudo apt install openssh-server
    sudo systemctl status ssh
    sudo systemctl enable ssh
    sudo ufw allow ssh
    ```

1. Install Git
    ```bash
    sudo apt-get install git
    ```

1. Install docker with root dirs support (for compiling Docker images from Docker)
    ```bash
    curl -fsSL https://get.docker.com/ -o get-docker.sh
    DRY_RUN=1 sudo sh ./get-docker.sh
    ```

1. Install pip for Python
    ```bash
    sudo apt-get install python3-pip
    ```

1. Install useful software (optional)
    ```bash
    sudo apt-get install htop
    sudo apt-get install net-tools
    ```

1. Add static IP for device (optional)


# Setup Jenkins

1. Create directory for Jenkins
    ```bash
    mkdir -m 777 -p /home/itmm/jenkins
    ```

1. Run Jenkins Docker image
    ```bash
    sudo docker run \
   -u 0 \
   --privileged \
   -d\
   -v /home/itmm/jenkins:/var/jenkins_home \
   -v /var/run/docker.sock:/var/run/docker.sock \
   -v $(which docker):/usr/bin/docker \
   -p 8080:8080 \
   -p 50000:50000 \
   --name dli-jenkins \
   -it jenkins/jenkins:lts-jdk11

    ```

1. Open Jenkins webpage in browser: `<machine_ip>:8080` and finish setup (create user, etc)

1. In Jenkins settings set the maximum number of concurrent jobs to 1

1. In Jenkins settings install additional plugins: 
    - Github Branch Source
    - Gradle
    - Pipeline
    - Pipeline: Stage View
    - SSH Build Agents
    - SSH Pipeline Steps
    - Timestamper

1. After installation and start of Jenkins connect to Jenkins docker using the command `docker attach` and install Python
    - `docker attach dli-jenkins`
    - `sudo apt install python3 python3-pip`

1. Disconnect from docker image using the hotkeys Ctrl+P and Ctrl+Q

# Create and run Jenkins pipeline

1. Open Jenkins webpage in browser: `<machine_ip>:8080`
    - In the main window, on the left there is a field with settings where you can configure the behavior of Jenkins or create new tasks. In the central part of the window there is a list of currently existing tasks.


1. Click button "Create Item"; in appeared window choose item "Pipeline"

1. Window with additional parameters appears; use default parameters for checkboxes, add GitHub repo path to "Project url" textbox, add source code from [src/deployment/jenkins/jenkins_pipeline.groovy](https://github.com/itlab-vision/dl-benchmark/pull/439/files#diff-38edca7811b8380008d2624ca2a30dbc0787b936e6c076cabac337dd50f19879) file to "Pipeline script" textbox and insert your credentials, click "Apply".