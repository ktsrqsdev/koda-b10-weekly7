FROM ubuntu:24.04

RUN apt-get update && apt-get install -y openssh-server && rm -rf /var/lib/apt/lists/*
RUN mkdir -p /var/run/sshd

RUN useradd -m -s /bin/bash kautsarqs && usermod -p '*' kautsarqs

RUN mkdir -p /home/kautsarqs/.ssh
COPY authorized_keys /home/kautsarqs/.ssh/authorized_keys
RUN chmod 700 /home/kautsarqs/.ssh
RUN chmod 600 /home/kautsarqs/.ssh/authorized_keys
RUN chown -R kautsarqs:kautsarqs /home/kautsarqs/.ssh

RUN sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
RUN sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
RUN sed -i 's/^#\?PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config

CMD ["/usr/sbin/sshd", "-D"]