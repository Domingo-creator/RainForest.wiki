+ {
+  entities: {
+    products: {
+      1: {
+        id: 1,
+        name: 'Echo Dot'
+        price: 49.99
+        body: "Alexa says hi",
+        category: 'Electronics'
+      },
+      2: {
+        id: 2,
+        name: 'Tide Pods',
+        price: 19.99
+        body: "washy washy",
+        category: household
+      },
+    },
+    users: {
+      11: {
+        id: 11,
+        username: "mr_user",       
+      },
+      25: {
+        id: 25,
+        username: "sir_uses_a_lot",
+      }
+    },
+    reviews: {
+        1: {
+           id: 1, 
+           userId: 2,
+           productId: 1
+        }
+    }
+    products_in_cart: {
+        1: {
+           id: 1, 
+           userId: 2,
+           productId: 1
+        }
+    }
+  },
+  ui: {
+    loading: true/false,
+    modal: true/false
+  },
+  errors: {
+    login: ["Incorrect username/password combination"],
+  },
+  session: { currentUserId: 25 }
+}