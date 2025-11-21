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