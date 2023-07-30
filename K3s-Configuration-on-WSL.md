##  **K3s Installation**

    $ curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC='--write-kubeconfig-mode=644' sh -

    $ sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown $USER: ~/.kube/config && unset KUBECONFIG
    
    $ sudo chown -R $(id -u):$(id -g) $HOME/.kube/

    $ export KUBECONFIG=~/.kube/config
