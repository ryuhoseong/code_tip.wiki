### ver.5.0, ver.5.2.1
- Multi module
 - setting.gradle 에 *include '[module명]'* 추가
 - build.gradle 에 추가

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
