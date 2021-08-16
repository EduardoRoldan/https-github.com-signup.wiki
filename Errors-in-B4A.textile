Error:  java.lang.NoClassDefFoundError: anywheresoftware.b4h.okhttp.OkHttpClientWrapper$PostPayload
	
Acontece quando a Library OkHttpUtils2 está em conflito com outra library.
	
Como Corrigir:	

	
a) Retire as librarys que não estão sendo utilizadas.
b) Pegue um projeto que esta funcionando compare as librarys que estão nele e deixe iguais.
c) Retire todas as librarys e carregue somente as que o projeto informar que esta faltando.
d) Retire uma a uma as librarys e comente as que der erro até funcionar.
e) Retire a library OkHttp e OKHttpUtils2, salve o projeto e compile, saia coloque-as novamente e compilie.
f) Troque a library OkHttp e OKHttpUtils2 pela Http e HttpUtils2.