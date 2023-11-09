**$ vault secrets enable -path=satya kv** 

**$ vault kv put -path=satya/user01 username=passwd** 

**$ vault kv get -format=json satya/user1**

**$ vault kv get satya/user1**

**$ vault kv delete satya/user1**

**$ vault secrets list**

**$ vault secrets disable satya**

**$ vault secrets enable satya**

##Enable Secret Engine aws

****