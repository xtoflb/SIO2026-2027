# Wazuh

## script glpi.sh
```bash
#!/bin/bash
# Script Active Response Wazuh → GLPI
# Version améliorée avec logs et mapping gravité → priorité

GLPI_URL="http://192.168.10.6/apirest.php"
APP_TOKEN="IbQdjd32WUg5wAJrpQb7ZwnWdyVHLfITNriLrQHy"
USER_TOKEN="wPNzhNzcwZNdabEJFBVzT4xkBg2BnWyZwQhlDWhv"

LOGFILE="/var/log/glpi_ticket.log"

# Lire tout le JSON d’entrée (multi-lignes possible)
INPUT_JSON=$(cat)

ALERT_DATE=$(date '+%Y-%m-%d %H:%M:%S %z')

echo "$(date) - Script exécuté par Wazuh" >> /var/log/glpi_ticket.log
echo "$INPUT_JSON" >> /var/log/glpi_ticket.log

# Extraire infos utiles avec jq
RULE_ID=$(echo "$INPUT_JSON" | jq -r '.parameters.alert.rule.id')
RULE_DESC=$(echo "$INPUT_JSON" | jq -r '.parameters.alert.rule.description')
AGENT_NAME=$(echo "$INPUT_JSON" | jq -r '.parameters.alert.agent.name')
SRC_IP=$(echo "$INPUT_JSON" | jq -r '.parameters.alert.data.srcip // empty')
SEVERITY=$(echo "$INPUT_JSON" | jq -r '.parameters.alert.rule.level')
LOG=$(echo "$INPUT_JSON" | jq -r '.parameters.alert.full_log')

# Mapping gravité Wazuh (level) → priorité GLPI
if [ "$SEVERITY" -le 3 ]; then
  PRIORITY=1   # Faible
elif [ "$SEVERITY" -le 7 ]; then
  PRIORITY=3   # Moyen
else
  PRIORITY=5   # Critique
fi

# Ouvrir une session GLPI
SESSION_TOKEN=$(curl -s -X GET \
  -H "Authorization: user_token $USER_TOKEN" \
  -H "App-Token: $APP_TOKEN" \
  "$GLPI_URL/initSession" | jq -r '.session_token')

# Créer le ticket
RESPONSE=$(curl -s -X POST \
  -H "Content-Type: application/json" \
  -H "App-Token: $APP_TOKEN" \
  -H "Session-Token: $SESSION_TOKEN" \
  -d "{
    \"input\": {
      \"name\": \"Alerte Wazuh - $RULE_DESC\",
      \"content\": \"🚨 Alerte Wazuh\n\n- Date alerte : $ALERT_DATE\n- Règle ID : $RULE_ID\n- Description : $RULE_DESC\n- Agent : $AGENT_NAME\n- Source IP : $SRC_IP\n- Gravité : $SEVERITY\n- Log : $LOG\",
      \"priority\": $PRIORITY,
      \"urgency\": 3,
      \"impact\": 3,
      \"status\": 1,
      \"type\": 1,
      \"itilcategories_id\": 2
    }
  }" \
  "$GLPI_URL/Ticket")

# Fermer la session
curl -s -X GET \
  -H "App-Token: $APP_TOKEN" \
  -H "Session-Token: $SESSION_TOKEN" \
  "$GLPI_URL/killSession" > /dev/null

# Log local pour suivi
echo "$(date '+%Y-%m-%d %H:%M:%S') - Ticket créé : Règle=$RULE_ID, Desc=$RULE_DESC, IP=$SRC_IP, Gravité=$SEVERITY, Priorité=$PRIORITY" >> "$LOGFILE"
```

Test du script
```bash
echo '{"parameters":{"alert":{"rule":{"id":"5710","description":"Tentative brute force SSH","level":10},"agent":{"id":"001","name":"srv-web"},"data":{"srcip":"172.16.0.50"},"full_log":"sshd failed login"}}}' | /var/ossec/active-response/bin/glpi_ticket.sh
```
