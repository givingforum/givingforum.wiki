{ "rules_password_reset_redirect" : {
    "LABEL" : "Password Reset Redirect",
    "PLUGIN" : "reaction rule",
    "REQUIRES" : [ "rules" ],
    "ON" : [ "user_update" ],
    "DO" : [
      { "redirect" : { "url" : "user\/[account:uid]\/edit\/redhen_contact", "force" : 0 } }
    ]
  }
}