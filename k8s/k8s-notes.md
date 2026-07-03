## 1. Cloud Controller Manager(CCM)
LoadBalance 类型的Service需要调用云厂商API创建公网IP
基本流程是
```
用户创建 LoadBalancer 类型的Service
        ↓
kube-apiserver 存储到 etcd
        ↓
Cloud Controller Manager 检测到
        ↓
调用云厂商特定 API
        ↓
创建云负载均衡器 + 公网 IP
        ↓
更新 Service 的 status.loadBalancer.ingress
```
此处的ingress并非k8s原生的Ingress资源的含义

## 2. ClusterRole中update与patch
![](../images/k8s/k8s_notes_pic_001.jpg)

update：PUT请求，全量替换
patch：PATCH请求，修改特定字段

## 3. 容器内的共享内存 /dev/shm占用的内存是计入容器的 request memory的
![](../images/k8s/k8s_notes_pic_002.jpg)

## 4. 动态设备文件默认不占用内存

/dev/下的设备节点本身存在内存文件系统tmpfs中，用多少占多少

![](../images/k8s/k8s_notes_pic_005.jpg)

![](../images/k8s/k8s_notes_pic_003.jpg)

/dev/下其它设备为字符设备

![](../images/k8s/k8s_notes_pic_004.jpg)

## 5. Pod内访问Kubernete API

pod内访问k8s API需要传递ca证书，pod通过声明ServiceAccount后，k8s Admission Controller会自动给pod添加对应权限的volumeMount，挂载到每个容器内部

![](../images/k8s/k8s_notes_pic_006.jpg)

![](../images/k8s/k8s_notes_pic_007.jpg)

这里的kube-api-access-djnm9 整合了serviceAccountToken、configmap、downwardAPI三种数据来源，分别提供了Token(RBAC权限)、kube-root-ca.crt(防止中间人攻击)、namespace(当前pod所在命名空间)，容器内的信息如下：
![](../images/k8s/k8s_notes_pic_008.jpg)

pod内服务代码初始化k8s客户端
```
import (
    "k8s.io/client-go/kubernetes"
    "k8s.io/client-go/rest"
    "k8s.io/client-go/informers"
    "k8s.io/client-go/tools/cache"
)

func NewK8sClient() (*kubernetes.Clientset, error) {
    var cfg *rest.Config
    var err error
    cPath := os.Getenv("KUBERNETES_CONFIG_PATH")
    if cPath != "" {
        cfg, err = clientcmd.BuildConfigFromFlags("", cPath)
        if err != nil {
            return nil, fmt.Errorf("failed to get cluster config from %q: %w", cPath, err)
        }
    } else {
        cfg, err = rest.InClusterConfig()
        if err != nil {
            return nil, fmt.Errorf("failed to get cluster config: %w", err)
        }
    }
    client, err := kubernetes.NewForConfig(cfg)
    if err != nil {
        return nil, fmt.Errorf("failed to create client: %w", err)
    }

    return client, nil
}

func RunController(clientset kubernetes.Interface) {
    // 获取当前 Pod 的命名空间（从挂载的文件读取）
    namespaceBytes, err := os.ReadFile("/var/run/secrets/kubernetes.io/serviceaccount/namespace")
    namespace := "default"
    if err == nil {
        namespace = string(namespaceBytes)
    }

    klog.Infof("Starting controller in namespace: %s", namespace)

    // 创建 informer 监听 Service 变化
    factory := informers.NewSharedInformerFactoryWithOptions(
        clientset,
        30*time.Second,
        informers.WithNamespace(namespace),
    )

    serviceInformer := factory.Core().V1().Services().Informer()

    serviceInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
        AddFunc: c.handleServiceAdd,
        UpdateFunc: c.handleServiceUpdate,
        DeleteFunc: c.handleServiceDelete,
    })

    // 启动 informer
    stopCh := make(chan struct{})
    factory.Start(stopCh)
    factory.WaitForCacheSync(stopCh)

    <-stopCh
}
```

*注：Downward API由kubelet 主动注入到容器内，与Kubernetes client不同，不经过 API Server 的鉴权*

## 6. k8s client 调试
分集群内(operator/csi插件pod内部)和集群外调试，调用的代码函数参数略微不同，但基本通用
可在集群外先进行调试，再移到内部去
比如获取namespace的uuid
等价于命令行使用
```
kubectl get ns kube-system -o 'jsonpath={.metadata.uid}'
```
集群外代码调试dlv debug
![](../images/k8s/k8s_notes_pic_009.jpg)

执行结果
![](../images/k8s/k8s_notes_pic_010.jpg)

调试代码example：https://github.com/kubernetes/client-go#how-to-use-it

![](../images/k8s/k8s_notes_pic_011.jpg)

集群内：https://github.com/kubernetes/client-go/blob/master/examples/in-cluster-client-configuration

集群外：https://github.com/kubernetes/client-go/blob/master/examples/out-of-cluster-client-configuration

集群内权限流程：
（1）pod配置serviceaccount / role /rolebinding，指定权限
（2）pod内服务通过rest.InClusterConfig()读取容器内部的账号和pki密钥配置等文件初始化k8sclient

集群外，直接读取~/.kube/config 初始化client

## 7. k8s db 操作
列出所有keys
```
etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key --prefix --keys-only \
  get /
```
![](../images/k8s/k8s_notes_pic_012.jpg)

查看特定key取值
```
etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  --prefix --keys-only=false -w json \
  get /registry/namespaces/xstore-xbs
```

![](../images/k8s/k8s_notes_pic_013.jpg)

![](../images/k8s/k8s_notes_pic_014.jpg)

注：可-w指定不同输出信息格式

## 8. Pod命名空间与infra容器
同一个pod内的容器共享ipc/network/uts命名空间
同一个pod下的容器 crictl ps
![](../images/k8s/k8s_notes_pic_015.jpg)

容器使用的命名空间
![](../images/k8s/k8s_notes_pic_016.jpg)

通过ps 查看容器进程，包括infra容器(上述进程号20108)和业务容器

![](../images/k8s/k8s_notes_pic_017.jpg)

通过系统文件查看ns下ipc/net/uts指向同样的内核资源
![](../images/k8s/k8s_notes_pic_018.jpg)

以上可以看出：相同 Pod 的不同容器：net、ipc、uts 的 inode 编号相同，都是软连接到pause沙箱容器进程；不同容器其mnt、pid（默认）、user 的 inode 编号
同一个pod内的容器属于同一个sandbox
![](../images/k8s/k8s_notes_pic_019.jpg)

节点上可通过crictl pods 和 crictl inspectp 查看pod信息
![](../images/k8s/k8s_notes_pic_020.jpg)

实际上这个sandbox即通过infra容器实现pod内共享命名空间
注：手动模拟可通过crictl runp && crictl run --sandbox 模拟一个pod多个容器的场景

## 9. 查看是否为 static pod
static pod是在k8s启动时创建的，启动时会生成对应的清单描述文件 /etc/kubernetes/manifests
![](../images/k8s/k8s_notes_pic_021.jpg)

通过 describe 查看ownerReferences 是否为 Node，如果是则为static pod
![](../images/k8s/k8s_notes_pic_022.jpg)
