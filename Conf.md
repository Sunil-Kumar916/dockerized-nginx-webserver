# dockerized-nginx-webserver
Migrated website from host NGINX to Docker on ****-WEB01

 160  dpkg -l | grep -iE 'docker|containerd|runc' || echo "No apt docker packages"
  161  snap list 2>/dev/null | grep -i docker || echo "No snap docker"
  187  sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
  188  sudo chmod a+r /etc/apt/keyrings/docker.asc
  189  sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
  191  URIs: https://download.docker.com/linux/ubuntu
  195  Signed-By: /etc/apt/keyrings/docker.asc
  198  sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  199  sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
  208  sudo systemctl enable --now docker
  209  sudo systemctl restart docker
  210  sudo docker --version && sudo docker compose version && systemctl is-active docker && df -h /
  211  sudo usermod -aG docker webadmin
  212  newgrp docker
  214  docker info --format 'Server: {{.ServerVersion}} | LogDriver: {{.LoggingDriver}}'
  215  docker run --rm hello-world && docker rmi hello-world
  222  sudo mkdir -p /opt/docker/academy/{html,nginx}
  223  sudo chown -R webadmin:webadmin /opt/docker/academy
  224  cp -a /var/www/academy/. /opt/docker/academy/html/
  225  cat <<'EOF' > /opt/docker/academy/nginx/default.conf
  245  cat <<'EOF' > /opt/docker/academy/compose.yaml
  265  cd /opt/docker/academy && docker compose up -d
  266  docker ps
  270  docker compose -f /opt/docker/academy/compose.yaml logs --tail=15
  272  docker compose -f /opt/docker/academy/compose.yaml logs --tail=10

