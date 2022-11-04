SSH from one instance to the other \
host1 3.122.192.101  172.31.38.38 \
host2 18.184.164.52  172.31.41.74 \

# on host 1 you need to create key:\
cd .ssh/ \
ssh-keygen

# you need to send key to another machine: \
ssh-copy-id ec2-user@public_ip

# you need to pay attention to properties regarding authentication: \
cd /etc/ssh \
sudo nano sshd_config

host1 and host2 \
PubkeyAuthentication yes \
PasswordAuthentication yes

restart sshd \

# in case you still don't have permissions, you need to set up new password for a new user ec2-user and then enter the machine using password and change properties for ssh