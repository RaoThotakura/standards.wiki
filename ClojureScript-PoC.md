## login.html

<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>First Login by Clojurescript</title>
    <!--[if lt IE 9]>
    <script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
    <![endif]-->
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <h1>Hello, Welcome to Clojure Family </h1>
  <!-- Script 2.2 - login.html -->
    <form action="authenticate" method="post" id="loginForm">
        <fieldset>
            <legend>Login</legend>
            <div>
              <label for="email">Email Address</label>
              <input type="email" name="email" id="email"
                     placeholder="email"
                     title="Type a well formed email!"
                     pattern="^[_a-z0-9-]+(\.[_a-z0-9-]+)*@[a-z0-9-]+(\.[a-z0-9-]+)*(\.[a-z]{2,4})$"
                     required>
            </div>
            <div>
              <label for="password">Password</label>
              <input type="password" name="password" id="password"
                     placeholder="password"
                     pattern="^(?=.*\d).{4,8}$"
                     title="Password is from 4 to 8 chars with 1 number!"
                     required>
            </div>
            <div>
              <label for="login"></label>
              <input type="submit" value="Login &rarr;" id="login">
            </div>
        </fieldset>
    </form>    
   <!--h2>Generation of Web Content Delivery Vehicles </h2>
    <ol>
	<li>HTML; Java Applet, Java AWT (Abstract Widget Toolkit)</li>
	<li>HTML, CGI, PERL</li>
	<li>ASP, VB, IIS</li>
	<li>HTML, Server side JavaScript, Broadvision</li>
	<li>Java, WebLogic, J2EE (Servlet, JSP, JNDI)</li>
	<li>Java, ATG Dynamo (DSP, JHTML, Droplet)</li>
	<li>Java, Apache Tomcat, JSP, Tag Library</li>
	<li>Java, Apache Struts MVC (Tiles, JSTL)</li>
	<li>Java, Stripes Framework (JSTL)</li>
	<li>XML, XSD, XSLT, XForms</li>
	<li>maxcode, XPT (xsd, xml, xslt based)</li>
	<li>AWK, PERL, HTML, Files</li>
	<li>Flash, Flex, AIR</li>
	<li>HTML, AJAX</li>
	<li>Microsoft .Net (VB.net, ASP.net, C#)</li>
	<li>HTML, Linux, Apache, MySQL, PHP (LAMP)</li>
	<li>Ruby, Rails, Embedded Ruby, DSL, Mongrel, WEBrick</li>
	<li>Clojure, Clojurescript, Compojure, Ring, Domina, Hiccup, sablono, garden</li>
    </ol-->
    <script src="js/login.js"></script>
    <script>
      modern_cljs.login.regit();
    </script>    
</body>
</html>

## authenticate.cljs

(ns modern-cljs.login)

(def ^:dynamic password-re #"^(?=.*d).{4,8}$")

(def ^:dynamic email-re #"^[_a-z0-9-]+(.[_a-z0-9-]+)*@[a-z0-9-]+(.[a-z0-9-]+)*(.[a-z]{2,4})$")

(declare validate-email validate-pwd)

(defn authenticate-user [email password]
(if (or (empty? email) (empty? password))
(str "Complete the login form") (if (and (validate-email email) (validate-pwd password))

(str email " and " password "passed validation"))))
(defn validate-email [email]
(if (re-matches email-re email) true))
(defn validate-pwd [password]
(if (re-matches password-re password) true))

## connect.cljs
(ns modern-cljs.connect

  (:require [clojure.browser.repl :as repl]))
(repl/connect "http://localhost:9000/repl")

## login.clj
(ns modern-cljs.login

  (:require [modern-cljs.login.validators :refer [user-credential-errors]]
            [modern-cljs.login.java.validators :refer [email-domain-errors]]))
(defn authenticate-user [email]

  (if (or (boolean (user-credential-errors email password)) 
          (boolean (email-domain-errors email)))
    (str "Please complete the form.")
    (str email " and " password
           " passed the formal validation, but we still have to authenticate you")))

## login.cljs
(ns modern-cljs.login

  (:require-macros [hiccups.core :refer [html]]
                   [shoreleave.remotes.macros :as shore-macros])
  (:require [domina :refer [by-id by-class value append! prepend! destroy! attr log]]
            [domina.events :refer [listen! prevent-default]]
            [hiccups.runtime :as hiccupsrt]
            [modern-cljs.login.validators :refer [user-credential-errors]]
            [shoreleave.remotes.http-rpc :refer [remote-callback]]))
(defn validate-email-domain [email]

  (remote-callback :email-domain-errors
                   [email]
                   #(if %
                      (do
                        (prepend! (by-id "loginForm")
                                  (html [:div.help.email "The email domain doesn't exist."]))
                        false)
                      true)))
(defn validate-email [email]

  (destroy! (by-class "email"))
  (if-let [errors (:email (user-credential-errors (value email) nil))]
    (do
      (prepend! (by-id "loginForm") (html [:div.help.email (first errors)]))
      false)
    (validate-email-domain (value email))))
(defn validate-password [password]

  (destroy! (by-class "password"))
  (if-let [errors (:password (user-credential-errors nil (value password)))]
    (do
      (append! (by-id "loginForm") (html [:div.help.password (first errors)]))
      false)
    true))
(defn validate-form [evt]

  (if-let [{e-errs :email p-errs :password} (user-credential-errors (value email) (value password))]
    (if (or e-errs p-errs)
      (do
        (destroy! (by-class "help"))
        (prevent-default evt)
        (append! (by-id "loginForm") (html [:div.help "Please complete the form."])))
      (prevent-default evt))
    true))
(defn ^:export init []

  (if (and js/document
           (aget js/document "getElementById"))
    (let [email (by-id "email")
          password (by-id "password")]
      (listen! (by-id "submit") :click (fn [evt] (validate-form evt email password)))
      (listen! email :blur (fn [evt] (validate-email email)))
      (listen! password :blur (fn [evt] (validate-password password))))))

## remotes.clj

(ns modern-cljs.remotes

  (:require [modern-cljs.core :refer [handler]]
            [compojure.handler :refer [site]]
            [shoreleave.middleware.rpc :refer [defremote wrap-rpc]]
            [modern-cljs.login :refer [validate-email validate-pwd]]
            ))
(defremote decorate-logon [email]

  (-> (if (and (validate-email email) (validate-pwd password))
(str email " and " password "passed validation"))))

(def app (-> (var handler)

             (wrap-rpc)
             (site)))

## validators.clj

(ns modern-cljs.login.validators

  (:require [valip.core :refer [validate]]
            [valip.predicates :refer [present? matches email-address?]]))
(def ^:dynamic *re-password* #"^(?=.*\d).{4,8}$")

(defn user-credential-errors [email]

  (validate {:email email :password password}
            [:email present? "Email can't be empty."]
            [:email email-address? "The provided email is invalid."]
            [:password present? "Password can't be empty."]
            [:password (matches *re-password*) "The provided password is invalid."]))