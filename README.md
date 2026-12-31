#!/bin/bash
set -Eeuo pipefail
 
export DEBIAN_FRONTEND=noninteractive
 
if [[ $EUID -ne 0 ]]; then
    echo "ERROR: Run this script using sudo."
    exit 1
fi
 
echo "========================================="
echo " AUTOMATED JENKINS INSTALLATION"
echo " Ubuntu 22.04 LTS"
echo "========================================="
 
# Step 1: Install prerequisites
echo "[1/6] Installing prerequisites..."
 
apt-get update -y
apt-get install -y wget curl gnupg ca-certificates fontconfig
 
# Step 2: Install Java 21
echo "[2/6] Installing Java 21..."
 
if ! apt-cache show openjdk-21-jre-headless >/dev/null 2>&1; then
    apt-get install -y software-properties-common
    add-apt-repository -y ppa:openjdk-r/ppa
    apt-get update -y
fi
 
apt-get install -y openjdk-21-jre-headless
 
java -version
 
# Step 3: Configure Jenkins repository
echo "[3/6] Configuring Jenkins repository..."
 
install -d -m 0755 /etc/apt/keyrings
 
wget -q -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
 
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
> /etc/apt/sources.list.d/jenkins.list
 
# Step 4: Install Jenkins
echo "[4/6] Installing Jenkins..."
 
apt-get update -y
apt-get install -y jenkins
 
# Step 5: Start Jenkins
echo "[5/6] Starting Jenkins..."
 
systemctl daemon-reload
systemctl enable --now jenkins
 
# Wait for Jenkins service
for i in $(seq 1 60); do
    if systemctl is-active --quiet jenkins; then
        break
    fi
    sleep 2
done
 
if ! systemctl is-active --quiet jenkins; then
    echo "ERROR: Jenkins service failed."
    journalctl -u jenkins -n 50 --no-pager
    exit 1
fi
 
# Step 6: Capture password
echo "[6/6] Capturing Jenkins initial password..."
 
PASSWORD_FILE="/var/lib/jenkins/secrets/initialAdminPassword"
OUTPUT_FILE="/root/jenkins-credentials.txt"
 
for i in $(seq 1 120); do
    if [[ -s "$PASSWORD_FILE" ]]; then
        break
    fi
    sleep 2
done
 
if [[ ! -s "$PASSWORD_FILE" ]]; then
    echo "ERROR: Jenkins password not generated."
    journalctl -u jenkins -n 50 --no-pager
    exit 1
fi
 
JENKINS_PASSWORD=$(cat "$PASSWORD_FILE")
SERVER_IP=$(hostname -I | awk '{print $1}')
 
umask 077
 
cat > "$OUTPUT_FILE" <<EOF
Jenkins URL: http://${SERVER_IP}:8080
Username: admin (initial setup wizard)
Initial Password: ${JENKINS_PASSWORD}
EOF
 
chmod 600 "$OUTPUT_FILE"
 
echo ""
echo "========================================="
echo " JENKINS INSTALLATION SUCCESSFUL"
echo "========================================="
echo "Jenkins URL      : http://${SERVER_IP}:8080"
echo "Initial Password : ${JENKINS_PASSWORD}"
echo "Credentials File : ${OUTPUT_FILE}"
echo "Jenkins Status   : $(systemctl is-active jenkins)"
echo "========================================="
echo ""
echo "Open Jenkins in your browser to finish setup."
