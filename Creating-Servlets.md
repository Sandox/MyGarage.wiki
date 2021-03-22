*** Servlets are used to process Http Request for a website and returns a response after processing as sends it back to the browser **

**-- The name of the servlet and the url pattern where the servlet will be mapped to, Meaning whenrver localhost:8181/register is called the registerServlet will be called to handle the request & response. **
@WebServlet(name = "RegisterServlet", urlPatterns = "/register")
public class RegisterServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    }


-- Whenever a request to localhost:8181/register is made.. The doGet method gets called
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        getServletContext().getRequestDispatcher("/register.jsp").forward(request,response);

-- **ServletContext is like a servlet manager which lives on the web-server and plays the role to provide information on where you want to dispatch the request to.**

**-- Forward - The request and response to the page/servlet to be processed there**





}
