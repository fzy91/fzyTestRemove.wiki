{{ if eq .Values.global.k8s_version "1.9" }}
apiVersion: apps/v1 
kind: Deployment
metadata:
  name: {{.Chart.Name}}
  labels:
    {{ if .Values.stack }}
    stack-name: {{.Values.stack}}
    {{ end }}
    app: {{.Release.Name}}
    name: {{.Chart.Name}}
    chart: "{{ .Chart.Name }}-{{ .Chart.Version }}"
spec:
  {{ if eq .Values.global.lite_deploy_mode "TinyModel" }}
  replicas: {{.Values.basic.trm_instance_num}}
  {{ else }}
  replicas: {{.Values.basic.trm_instance_num_ha}}
  {{ end }}
  {{ if eq .Values.global.deploy_scene "multi-az" }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1
  {{ end }}
  selector:
    matchLabels:
     {{ if .Values.stack }}
     stack-name: {{.Values.stack}}
     {{ end }}
     app: {{.Release.Name}}
  template:
    metadata:
      annotations:
        pod.alpha.kubernetes.io/initialized: "true"
        pod.alpha.kubernetes.io/init-containers: '[
            {
                "name": "trm-bootstrap",
                "image": "{{.Values.global.dockyard_ip}}:{{.Values.global.dockyard_port}}/{{.Values.global.dockyard_user}}/euleros:{{.Values.basic.base_image_version}}",
                "imagePullPolicy": "IfNotPresent",
                "command": [
                    "/bin/sh", 
                    "-c", 
                    "sudo mkdir -p /var/paas/sys/log/trm-apiserver; sudo chown -R paas:paas /var/paas/sys/log/trm-apiserver; chmod 750 /var/paas/sys/log/trm-apiserver; touch /var/paas/sys/log/trm-apiserver/trm-apiserver.log; mkdir -p /var/paas/sys/log/trm-apiserver/talcmon; sudo chown -R paas:paas /var/paas/sys/log/trm-apiserver/talcmon; chmod 750 /var/paas/sys/log/trm-apiserver/talcmon; chmod 600 /var/paas/sys/log/trm-apiserver/*.log"
                ],
                "volumeMounts": [
                    {
                      "name": "trm-log",
                      "mountPath": "/var/paas/sys/log/trm-apiserver"
                    }
                ]
            }
        ]'
      labels:
        {{ if .Values.stack }}
        stack-name: {{.Values.stack}}
        {{ end }}
        app: {{.Release.Name}}
    spec:
      tolerations:
      - key: "node.alpha.kubernetes.io/notReady"
        operator: "Exists"
        effect: NoExecute
      - key: "node.alpha.kubernetes.io/unreachable"
        operator: "Exists"
        effect: NoExecute
      {{ if eq .Values.global.deploy_scene "multi-az" }}
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values: ["{{.Release.Name}}"]
            numOfMatchingPods: "1"
            topologyKey: kubernetes.io/availablezone
      {{ else }}
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values: ["{{.Release.Name}}"]
            numOfMatchingPods: "1"
            topologyKey: kubernetes.io/hostname
      {{ end }}
      
      securityContext:
        runAsUser: 1000
      volumes:
      - name: trm-log
        hostPath:
          path: "/var/paas/sys/log/trm-apiserver"
      - name: icagent-sample
        hostPath:
          path: "/var/share/oss/manager/ICProbeAgent/sample/"
      - name: localtime
        hostPath:
          path: "/etc/localtime"
      - name: cipher
        hostPath:
          path: "/var/paas/srv/kubernetes"
      - name: ssl
        secret:
          secretName: tenant-management-service-server
          items:
          - key: ca.crt
            path: trust.cer
            mode: 0600
          - key: tls.crt
            path: server.cer
            mode: 0600
          - key: tls.key.pwd
            path: server_key.pem
            mode: 0600
          - key: tls.key
            path: tls.key
            mode: 0600
          - key: pwd
            path: cert_pwd
            mode: 0600
      nodeSelector:
        {{.Values.global.service_namespace}}.trm: trm
      containers:
      - name: trm
        image: {{.Values.global.dockyard_ip}}:{{.Values.global.dockyard_port}}/{{.Values.global.dockyard_user}}/tenant-resource-manager:{{.Values.basic.trm_version}}
        imagePullPolicy: "IfNotPresent"
        command:
          - /bin/sh
          - -c
          - chmod 750 /var/paas/tenant-resource-manager/tenant-resource-manager; sudo chown -R paas:paas /var/paas/secrets; /var/paas/tenant-resource-manager/start.sh --cfe_ns_endpoint=https://kube-apiserver.{{.Values.global.service_namespace}}.svc.cluster.local:{{.Values.global.manage_kubeapiserver_port}} --iam_endpoint=https://{{.Values.global.iam_apiserver_addr}}:{{.Values.global.iam_apiserver_port}} --iamproxy_endpoint=https://iam-proxy.{{.Values.global.service_namespace}}.svc.cluster.local:{{.Values.global.iamproxy_apiserver_port}}  --psm_endpoint=https://psm.{{.Values.global.service_namespace}}.svc.cluster.local:{{.Values.global.psm_apiserver_port}} --swr_endpoint=https://{{.Values.global.tenant_dockyard_ip}}:{{.Values.global.tenant_dockyard_port}} --ber_endpoint={{.Values.global.tenant_management_lb_ip}}:9999 --icagent_endpoint=https://{{.Values.global.tenant_management_lb_ip}}:{{.Values.global.dockyard_port}} --alm_endpoint=https://{{.Values.global.alarm_receiver_addr}}:{{.Values.global.alm_almreceiver_port}} --svcstg_version="{{.Values.basic.svcstg_version}}" --cluster_mode={{.Values.global.cluster_mode}} --fuxi_pkg_version={{.Values.global.fuxi_pkg_version}} --scale_mode={{.Values.global.scale_mode}} --region_id={{.Values.global.region_id}} --external_connect_flag={{.Values.global.external_connect_flag}} --lite_deploy_mode={{.Values.global.lite_deploy_mode}} --service_namespace={{.Values.global.service_namespace}} --max_projects={{.Values.global.max_projects}} --rate_enable={{.Values.global.rate_enable}} --domain_qps={{.Values.global.domain_qps}}  1>>/var/paas/sys/log/trm-apiserver/trm-apiserver.log 2>&1
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /v2/health
            port: 9763
            scheme: HTTPS
          initialDelaySeconds: 30
          periodSeconds: 30
          successThreshold: 1
          timeoutSeconds: 5
        env:
        - name: TRM_PD
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: passwd
        - name: TRM_USER
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: user
        - name: DB_IP
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: serverName
        - name: DB_PORT
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: port
        - name: TRMDB_NAME
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: dbName
        - name: PASS_ADMIN_USER
          valueFrom:
            secretKeyRef:
              name: paasadminkey
              key: user
        - name: PASS_ADMIN_PWD
          valueFrom:
            secretKeyRef:
              name: paasadminkey
              key: pwd
        - name: TLS_CRT
          valueFrom:
            secretKeyRef:
              name: tenant-management-service-server
              key: tls.crt
        - name: CA_CRT
          valueFrom:
            secretKeyRef:
              name: tenant-management-service-server
              key: ca.crt
        - name: TLS_KEY
          valueFrom:
            secretKeyRef:
              name: tenant-management-service-server
              key: tls.key
        - name: PAAS_CRYPTO_PATH
          value: "/var/paas/secrets/cipher"
        - name: SSL_ROOT
          value: "/var/paas/secrets/ssl"
        - name: CIPHER_ROOT
          value: "/var/paas/secrets/cipher"
        - name: APP_ROOT
          value: "/var/paas/er"
        - name: APP_NAME
          value: {{.Chart.Name}}
        - name: TalcLogPath
          value: "/var/paas/sys/log/trm-apiserver/talcmon/"
        resources:
          limits:
            cpu: '0.5'
            memory: 1024M
        securityContext:
          readOnlyRootFilesystem: false
        ports:
        - containerPort: 9763
          protocol: TCP
        readinessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - /var/paas/tenant-resource-manager/health_check.sh
          initialDelaySeconds: 30
          timeoutSeconds: 20
        volumeMounts:
        -
          name: localtime
          mountPath: "/etc/localtime"
          readOnly: true
        -
          name: trm-log
          mountPath: "/var/paas/sys/log/trm-apiserver"
          policy:
            logs:
              rotate: Daily
          readOnly: false
        -
          name: cipher
          mountPath: "/var/paas/secrets/cipher/"
          readOnly: true
        -
          name: ssl
          mountPath: "/var/paas/secrets/ssl/internal/"
        -
          name: icagent-sample
          mountPath: "/var/share/oss/manager/ICProbeAgent/sample/"
          readOnly: false
{{else}}
apiVersion: extensions/v1beta1 
kind: Deployment
metadata:
  name: {{.Chart.Name}}
  labels:
    {{ if .Values.stack }}
    stack-name: {{.Values.stack}}
    {{ end }}
    app: {{.Release.Name}}
    name: {{.Chart.Name}}
    chart: "{{ .Chart.Name }}-{{ .Chart.Version }}"
spec:
  {{ if eq .Values.global.lite_deploy_mode "TinyModel" }}
  replicas: {{.Values.basic.trm_instance_num}}
  {{ else }}
  replicas: {{.Values.basic.trm_instance_num_ha}}
  {{ end }}
  {{ if eq .Values.global.deploy_scene "multi-az" }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1
  {{ end }}
  template:
    metadata:
      annotations:
        pod.alpha.kubernetes.io/initialized: "true"
        pod.alpha.kubernetes.io/init-containers: '[
            {
                "name": "trm-bootstrap",
                "image": "{{.Values.global.dockyard_ip}}:{{.Values.global.dockyard_port}}/{{.Values.global.dockyard_user}}/euleros:{{.Values.basic.base_image_version}}",
                "imagePullPolicy": "IfNotPresent",
                "command": [
                    "/bin/sh", 
                    "-c", 
                    "sudo mkdir -p /var/paas/sys/log/trm-apiserver; sudo chown -R paas:paas /var/paas/sys/log/trm-apiserver; chmod 750 /var/paas/sys/log/trm-apiserver; touch /var/paas/sys/log/trm-apiserver/trm-apiserver.log; mkdir -p /var/paas/sys/log/trm-apiserver/talcmon; sudo chown -R paas:paas /var/paas/sys/log/trm-apiserver/talcmon; chmod 750 /var/paas/sys/log/trm-apiserver/talcmon; chmod 600 /var/paas/sys/log/trm-apiserver/*.log"
                ],
                "volumeMounts": [
                    {
                      "name": "trm-log",
                      "mountPath": "/var/paas/sys/log/trm-apiserver"
                    }
                ]
            }
        ]'
        scheduler.alpha.kubernetes.io/tolerations: '[{"key": "taint.alpha.kubernetes.io/nodedown","value": "","effect": "NoExecute","operator": "Exists"}]'
        {{ if eq .Values.global.deploy_scene "multi-az" }}
        scheduler.alpha.kubernetes.io/affinity: '{"podAntiAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":[{"labelSelector":{"matchExpressions":[{"key":"app","operator":"In","values":["{{.Release.Name}}"]}]},"topologyKey":"kubernetes.io/availablezone"}]}}'
        {{ else }}
        scheduler.alpha.kubernetes.io/affinity: '{"podAntiAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":[{"labelSelector":{"matchExpressions":[{"key":"app","operator":"In","values":["{{.Release.Name}}"]}]},"topologyKey":"kubernetes.io/hostname"}]}}'
        {{ end }}
      labels:
        {{ if .Values.stack }}
        stack-name: {{.Values.stack}}
        {{ end }}
        app: {{.Release.Name}}
    spec:
      securityContext:
        runAsUser: 1000
      volumes:
      - name: trm-log
        hostPath:
          path: "/var/paas/sys/log/trm-apiserver"
      - name: icagent-sample
        hostPath:
          path: "/var/share/oss/manager/ICProbeAgent/sample/"
      - name: localtime
        hostPath:
          path: "/etc/localtime"
      - name: cipher
        hostPath:
          path: "/var/paas/srv/kubernetes"
      - name: ssl
        secret:
          secretName: tenant-management-service-server
          items:
          - key: ca.crt
            path: trust.cer
            mode: 0600
          - key: tls.crt
            path: server.cer
            mode: 0600
          - key: tls.key.pwd
            path: server_key.pem
            mode: 0600
          - key: tls.key
            path: tls.key
            mode: 0600
          - key: pwd
            path: cert_pwd
            mode: 0600
      nodeSelector:
        {{.Values.global.service_namespace}}.trm: trm
      containers:
      - name: trm
        image: {{.Values.global.dockyard_ip}}:{{.Values.global.dockyard_port}}/{{.Values.global.dockyard_user}}/tenant-resource-manager:{{.Values.basic.trm_version}}
        imagePullPolicy: "IfNotPresent"
        command:
          - /bin/sh
          - -c
          - chmod 750 /var/paas/tenant-resource-manager/tenant-resource-manager; sudo chown -R paas:paas /var/paas/secrets; /var/paas/tenant-resource-manager/start.sh --cfe_ns_endpoint=https://kube-apiserver.{{.Values.global.service_namespace}}.svc.cluster.local:{{.Values.global.manage_kubeapiserver_port}} --iam_endpoint=https://{{.Values.global.iam_apiserver_addr}}:{{.Values.global.iam_apiserver_port}} --iamproxy_endpoint=https://iam-proxy.{{.Values.global.service_namespace}}.svc.cluster.local:{{.Values.global.iamproxy_apiserver_port}}  --psm_endpoint=https://psm.{{.Values.global.service_namespace}}.svc.cluster.local:{{.Values.global.psm_apiserver_port}} --swr_endpoint=https://{{.Values.global.tenant_dockyard_ip}}:{{.Values.global.tenant_dockyard_port}} --ber_endpoint={{.Values.global.tenant_management_lb_ip}}:9999 --icagent_endpoint=https://{{.Values.global.tenant_management_lb_ip}}:{{.Values.global.dockyard_port}} --alm_endpoint=https://{{.Values.global.alarm_receiver_addr}}:{{.Values.global.alm_almreceiver_port}} --svcstg_version="{{.Values.basic.svcstg_version}}" --cluster_mode={{.Values.global.cluster_mode}} --fuxi_pkg_version={{.Values.global.fuxi_pkg_version}} --scale_mode={{.Values.global.scale_mode}} --region_id={{.Values.global.region_id}} --external_connect_flag={{.Values.global.external_connect_flag}} --lite_deploy_mode={{.Values.global.lite_deploy_mode}} --service_namespace={{.Values.global.service_namespace}} --max_projects={{.Values.global.max_projects}} --rate_enable={{.Values.global.rate_enable}} --domain_qps={{.Values.global.domain_qps}}  1>>/var/paas/sys/log/trm-apiserver/trm-apiserver.log 2>&1
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /v2/health
            port: 9763
            scheme: HTTPS
          initialDelaySeconds: 30
          periodSeconds: 30
          successThreshold: 1
          timeoutSeconds: 5
        env:
        - name: TRM_PD
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: passwd
        - name: TRM_USER
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: user
        - name: DB_IP
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: serverName
        - name: DB_PORT
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: port
        - name: TRMDB_NAME
          valueFrom:
            secretKeyRef:
              name: appdb-trm
              key: dbName
        - name: PASS_ADMIN_USER
          valueFrom:
            secretKeyRef:
              name: paasadminkey
              key: user
        - name: PASS_ADMIN_PWD
          valueFrom:
            secretKeyRef:
              name: paasadminkey
              key: pwd
        - name: TLS_CRT
          valueFrom:
            secretKeyRef:
              name: tenant-management-service-server
              key: tls.crt
        - name: CA_CRT
          valueFrom:
            secretKeyRef:
              name: tenant-management-service-server
              key: ca.crt
        - name: TLS_KEY
          valueFrom:
            secretKeyRef:
              name: tenant-management-service-server
              key: tls.key
        - name: PAAS_CRYPTO_PATH
          value: "/var/paas/secrets/cipher"
        - name: SSL_ROOT
          value: "/var/paas/secrets/ssl"
        - name: CIPHER_ROOT
          value: "/var/paas/secrets/cipher"
        - name: APP_ROOT
          value: "/var/paas/er"
        - name: APP_NAME
          value: {{.Chart.Name}}
        - name: TalcLogPath
          value: "/var/paas/sys/log/trm-apiserver/talcmon/"
        resources:
          limits:
            cpu: '0.5'
            memory: 1024M
        securityContext:
          readOnlyRootFilesystem: false
        ports:
        - containerPort: 9763
          protocol: TCP
        readinessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - /var/paas/tenant-resource-manager/health_check.sh
          initialDelaySeconds: 30
          timeoutSeconds: 20
        volumeMounts:
        -
          name: localtime
          mountPath: "/etc/localtime"
          readOnly: true
        -
          name: trm-log
          mountPath: "/var/paas/sys/log/trm-apiserver"
          policy:
            logs:
              rotate: Daily
          readOnly: false
        -
          name: cipher
          mountPath: "/var/paas/secrets/cipher/"
          readOnly: true
        -
          name: ssl
          mountPath: "/var/paas/secrets/ssl/internal/"
        -
          name: icagent-sample
          mountPath: "/var/share/oss/manager/ICProbeAgent/sample/"
          readOnly: false
{{end}}