## Introduction

This Wiki page explains the pros and cons of extending the User Entity

## Process
Let me explain this with an example. 

### Story
`As a developer, I want to capture the phone number of the user so that I can use it as one of the identifications for the user.`

To satisfy this condition we need to have another column in the User entity as this is directly related to the User entity. But jHipster doesn't recommend us to add directly extra columns in User entity. They recommend something called ExtraEntity. Below are the steps to follow.

1. JDL should be as below 

```
entity User

entity ExtUser {
 phoneNumber Number
}

relationship OneToOne {
  ExtUser{user} to User with jpaDerivedIdentifier
}
```

This JDL will create ExtUser POJO class as below (Sample)

```java
public class ExtUser implements Serializable {

    private static final long serialVersionUID = 1L;

    @Id
    private Long id;

    @Column(name = "phone_number")
    private String phoneNumber;
    
    @OneToOne
    @MapsId
    @JoinColumn(name = "id")
    private User user;
}
```

If you observe there is an annotation called ```@MapsId``` is being added which says that this ExtUser will not have a separate id instead it'll have the same id which user will have.

2. After this you can make changes by following this [Guide](https://www.jhipster.tech/tips/022_tip_registering_user_with_additional_information.html) as per your requirement.

### Pros
1. This will elemenate alot of burden for example as the entity will have one-to-one relation while deleting if you add **cacade all** ExtUser will be deleted automatically.
2. As ExtUser's id is same as User Id, if you want to have relations with User entity, you can simply create relations in the ExtUser

### Cons
If you don't do it carefully you'll run into many issues which makes code messy. Proper analysis and understanding of jhipster's generated code is required to make changes.