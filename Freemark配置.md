# Spring Boot中的FreeMarker配置
     # 指定HttpServletRequest的属性是否可以覆盖controller的model的同名项
     spring.freemarker.allow-request-override=false 
     # 指定HttpSession的属性是否可以覆盖controller的model的同名项
     spring.freemarker.allow-session-override=false 
     # 启用模板缓存
     spring.freemarker.cache=false 
     # 模板编码
     spring.freemarker.charset=UTF-8 
     # 检查模板位置是否存在
     spring.freemarker.check-template-location=true 
     # Content-Type值
     spring.freemarker.content-type=text/html 
     # 是否启用freemarker技术
     # spring.freemarker.enabled=true 
     # 设定所有request的属性在merge到模板的时候，是否要都添加到model中.
     spring.freemarker.expose-request-attributes=false 
     # 设定所有HttpSession的属性在merge到模板的时候，是否要都添加到model中.
     spring.freemarker.expose-session-attributes=false  
     # 设定是否以springMacroRequestContext的形式暴露RequestContext给Spring’s macro library使用
     spring.freemarker.expose-spring-macro-helpers=false
     # 热部署
     # spring.freemarker.prefer-file-system-access=true 
     # 前缀名
     # spring.freemarker.prefix= 
     # 所有视图的RequestContext属性的名称。
     # spring.freemarker.request-context-attribute=
     # Well-known FreeMarker keys which are passed to FreeMarker's Configuration. 
     # spring.freemarker.settings.*= 
     # 后缀名
     spring.freemarker.suffix=.ftl 
     # 模板加载路径
     spring.freemarker.template-loader-path=classpath:/templates/ 
     # 可以解析视图名称的白名单列表。
     # spring.freemarker.view-names= 
