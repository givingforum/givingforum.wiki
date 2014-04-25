**Replace existing "check" rule with:**
{ "commerce_payment_commerce_check" : {
    "LABEL" : "Check",
    "PLUGIN" : "reaction rule",
    "TAGS" : [ "Commerce Payment" ],
    "REQUIRES" : [ "commerce_order", "commerce_payment" ],
    "ON" : [ "commerce_payment_methods" ],
    "IF" : [
      { "commerce_order_contains_product_type" : {
          "commerce_order" : [ "commerce_order" ],
          "product_type" : { "value" : { "registration" : "registration" } },
          "operator" : "\u003E=",
          "value" : "1"
        }
      }
    ],
    "DO" : [
      { "commerce_payment_enable_commerce_check" : {
          "commerce_order" : [ "commerce-order" ],
          "payment_method" : "commerce_check"
        }
      }
    ]
  }
}

**Replace existing "bill me later" rule with:**
{ "rules_bill_me_later" : {
    "LABEL" : "Bill Me Later",
    "PLUGIN" : "reaction rule",
    "REQUIRES" : [ "rules", "commerce_order", "commerce_payment" ],
    "ON" : [ "commerce_payment_methods" ],
    "IF" : [
      { "user_has_role" : {
          "account" : [ "commerce-order:owner" ],
          "roles" : { "value" : { "3" : "3" } }
        }
      },
      { "commerce_order_contains_product_type" : {
          "commerce_order" : [ "commerce_order" ],
          "product_type" : { "value" : { "registration" : "registration" } },
          "operator" : "\u003E=",
          "value" : "1"
        }
      }
    ],
    "DO" : [
      { "commerce_payment_enable_commerce_check" : {
          "commerce_order" : [ "commerce-order" ],
          "payment_method" : "commerce_check"
        }
      }
    ]
  }
}