# zlmedia4j

基于Projector Reactor封装的Java版ZLMediaKit客户端SDK.

## 依赖

```xml

<dependencies>
    <dependency>
        <groupId>org.jetlinks</groupId>
        <artifactId>zlmedia4j-native</artifactId>
        <version>1.0.1</version>
    </dependency>

    <dependency>
        <groupId>org.jetlinks</groupId>
        <artifactId>zlmedia4j-native</artifactId>
        <version>1.0.1</version>
        <!-- linux-x86_64、linux-aarch_64、osx-x86_64、osx-aarch_64、windows-x86_64 -->
        <classifier>linux-x86_64</classifier>
    </dependency>
</dependencies>

```

快照版本需要使用一下仓库配置
```xml

<repository>
    <id>jetlinks-nexus</id>
    <name>Nexus Release Repository</name>
    <url>https://nexus.jetlinks.cn/content/groups/public/</url>
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
    </snapshots>
</repository>

```

## 原生运行包

`zlmedia4j-native/lib/<os>/<arch>.zip` 保存媒体引擎可执行文件及所需动态库，打包后保留为 `zlmedia-native/<os>/<arch>.zip`，由现有 Java 加载器解压。Windows x64、Linux x64 和 Linux ARM64 三个平台同步自 `jetlinks-ai-media-engine` 的 `56a0198` 源码；各平台同目录 JSON 记录完整源提交、能力及归档/逐文件 SHA-256。macOS 两种架构保留原有归档，其源码和能力不与本次三平台更新混用。

三平台启用 OpenSSL、WebRTC/SRTP、SRT、HLS、MP4 和 RTP 代理，未启用 SCTP DataChannel、Python 插件或硬件 AI Provider。Linux 使用 glibc 2.17 基线；软件解码诊断需运行环境另行提供 FFmpeg。国标语音对讲场景仍需平台对接 WebRTC 音频与 SIP/RTP 转发，并协商摄像头支持的 G.711A（PCMA）、G.711U（PCMU）等编码。

```shell
mvn -f zlmedia4j-native/pom.xml clean package -Pbuild-native,windows-x86_64 -DskipTests
mvn -f zlmedia4j-native/pom.xml clean package -Pbuild-all-native -DskipTests
```

单平台使用 `windows-x86_64`、`linux-x86_64` 或 `linux-aarch_64`，保留现有 `org.jetlinks:zlmedia4j-native` 坐标和 classifier。内嵌服务可能复用已经解压的运行目录；替换 JAR 后需核对实际执行文件的摘要，更新时先停止对应实例，再只替换可执行文件及动态库，保留配置和业务数据。

## Maven 快照发布

向 `jetlinks/zlmedia4j` 的 `1.1.x` 分支推送时，[发布工作流](.github/workflows/maven-publish.yml) 在 GitHub 托管的 `ubuntu-latest` 上使用 JDK 17 和 Maven Wrapper 构建全部模块。`build-all-native` 会同时打包各平台的原生制品。正式版本跳过部署，Linux 测试由独立工作流执行。

发布需要 GitHub Actions 密钥 `MAVEN_USERNAME` 和 `MAVEN_PASSWORD`，对应根 POM 中的 `snapshots` 仓库。

## 使用

```java

public static void main(String[] args) {

    //配置信息
    ZLMediaConfigs configs = new ZLMediaConfigs();

    configs.getPorts().setRtsp(11554);
    configs.getPorts().setRtmp(11935);
    configs.getPorts().setSrt(19000);

    EmbeddedProcessMediaRuntime runtime = new EmbeddedProcessMediaRuntime(
        //zlmedia的工作目录
        "target/zlmedia",
        configs);

    //启动并阻塞等待
    runtime.start().block();

    // 详细请看 ZLMediaOperations 相关接口
    ZLMediaOperations operations = runtime.getOperations();



}

```
