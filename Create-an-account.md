
# Create an account

## Create with a key

### Create a key

We can create an new key or import exported one.

```java
// create an new key
AergoKey key = new AergoKeyGenerator().create();

// import exported key. this key is encrypted with 'password'
String exportedKey = "47pArdc5PNS9HYY9jMMC7zAuHzytzsAuCYGm5jAUFuD3amQ4mQkvyUaPnmRVSPc2iWzVJpC9Z"
String decryptPassword = "password";
AergoKey key = AergoKey.of(exportedKey, decryptPassword);
```

### Create an account

We can create an account with a key.

```java
Account account = new AccountFactory().create(key);
```

## Create with address

You can create an account with address. Create account is unable to sign unless its stored in a server keystore and its unlocked.

```java
AccountAddress accountAddress = AccountAddress.of("AmLbHdVs4dNpRzyLirs8cKdV26rPJJxpVXG1w2LLZ9pKfqAHHdyg");
Account account = new AccountFactory().create(accountAddress);
```

## Export a private key

### From key

We can export private key as encrypted private key with encrypt password.

```java
AergoKey key = new AergoKeyGenerator().create();
String encryptPassword = "password";
String exported = key.export(encryptPassword).getEncoded();
```

### From account

We can export private key from account holding aergo key

```java
AergoKey key = new AergoKeyGenerator().create();
Account account = new AccountFactory().create(key);
String encryptPassword = "password";
String exported = account.getKey().export(encryptPassword).getEncoded();
```