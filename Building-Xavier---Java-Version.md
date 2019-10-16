## Clone Repo
`git clone `

## Build Xavier Java App
mvn clean install

## Build header files
` javah -classpath "/Users/kfmorton/CIL/xavier/target/classes"  -o wake-word-engine/jni/porcupine.h com.consciousntelligentlabs.xavier.wakeword.Porcupine;`

## Build/compline Porcupine.c 'C' with headers created from porcupine java class
`gcc -shared -O3 -fPIC -I/Users/kfmorton/CIL/xavier/wake-word-engine/jni  -I/usr/include -I/System/Library/Frameworks/JavaVM.framework/Headers -I/usr/lib/jvm/default/include -I/usr/lib/jvm/default/include/linux  /Users/kfmorton/CIL/xavier/wake-word-engine/Porcupine/lib/mac/x86_64/libpv_porcupine.a /Users/kfmorton/CIL/xavier/src/main/c/porcupine.c   -o wake-word-engine/jni/libpv_porcupine.so;`

