package com.example.testirovanie;

import javafx.application.Platform;
import org.junit.jupiter.api.BeforeAll;

import static org.junit.Assert.*;

public class UserTesting {

    @BeforeAll
    static void initJfxRuntime() {
        Platform.startup(() -> {});
    }

    @org.junit.Test
    public void getFirstName() {
        User user = new User("firstname","String lastName","zxc","123qweasd","String location","String gender");
        assertEquals("firstname", user.getFirstName());
    }

    @org.junit.Test
    public void setFirstName() {
        User user = new User("firstname","String lastName","String userName","123qweasd","String location","String gender");
        assertEquals("firstname", user.getFirstName());
    }

    @org.junit.Test
    public void setUserName() {
        User user = new User("firstname","String lastName","zxc","123qweasd","String location","String gender");
        assertEquals("zxc", user.getUserName());
    }

    @org.junit.Test
    public void getPassword() {
        User user = new User("firstname","String lastName","zxc","123qweasd","String location","String gender");
        assertEquals("123qweasd",user.getPassword());
    }
}
<img width="1265" alt="Снимок экрана 2022-12-24 в 11 49 37" src="https://user-images.githubusercontent.com/96514857/209428321-379fae5b-6dd5-49c6-88ae-114693997d26.png">
