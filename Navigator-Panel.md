The plugin adds a panel to NetBeans *Navigator* view showing the URL mappings of a `@Controller` / `@RestController` annotated class. The panel can be found after the *Members* one in the Navigator view top combo box.

![](images/navigator-panel.png)

Clicking on a row of the mappings table moves the cursor to the corresponding handler method and moves the focus to the editor window.

URLs are computed taking also into account the base path of an optional `@RequestMapping` annotation on the class. As you can see from the screenshot also the [new Spring 4.3 composed annotations](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#_web_improvements_3) are supported.
