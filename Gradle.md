* [[Multi_Module]]
* [[Dependencies]]

### ver.5.0, ver.5.2.1
- Multi module
 - setting.gradle 에 *include '[module명]'* 추가

<pre>
<code>
subprojects {

 apply plugin: 'java'

 sourceSets*.java.srcDirs*.each {
   if (!it.exists()) it.mkdirs()
 }
 sourceSets*.resources.srcDirs*.each {
   if (!it.exists()) it.mkdirs()
 }

}
</code>
</pre>

- java/gradle junit 5
<pre>
<code>
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.3.1'
    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.3.1'
}
</code>
