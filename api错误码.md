
    var errcode = {
        //通用
        parameter_lack:           { errcode: 9001, errmsg:"参数不完整" },
        parameter_error:          { errcode: 9002, errmsg:"参数错误" },

        //登录
        loginname_tooshort:       { errcode: 1002, errmsg:"用户名至少需要3个字符" },
        password_empty:           { errcode: 1003, errmsg:"密码不能为空" },
        password_tooshort:        { errcode: 1004, errmsg:"密码至少需要6个字符" },
        loginname_invalid:        { errcode: 1005, errmsg:"用户名不合法" },
        email_invalid:            { errcode: 1006, errmsg:"邮箱不合法" },
        mobile_invalid:           { errcode: 1007, errmsg:"手机号不合法" },
        mue_invalid:              { errcode: 1008, errmsg:"用户名、邮箱或手机号不合法" },
        mobile_used:              { errcode: 1009, errmsg:"手机号已被使用" },
        loginname_password_error: { errcode: 1010, errmsg:"用户名或密码错误" },
        mobile_not_activated:     { errcode: 1011, errmsg:"手机号码未激活" },
        user_already_activated:   { errcode: 1012, errmsg:"用户已激活" },
        user_not_exist:           { errcode: 1013, errmsg:"用户不存在" },
        mobile_error:             { errcode: 1014, errmsg:"手机号错误"},
        verifycode_error:         { errcode: 1015, errmsg:"验证码错误"},
        verifycode_expired:       { errcode: 1016, errmsg:"验证码已过期"},

        //主题
        topic_not_exist:          { errcode: 1101, errmsg:"此话题不存在或已被删除"},
        title_empty:              { errcode: 1102, errmsg:"标题不能是空的"},
        title_toolongortooshort:  { errcode: 1103, errmsg:"标题字数太多或太少"},
        content_empty:            { errcode: 1104, errmsg:"内容不可为空"},
        up_myself:                { errcode: 1105, errmsg:"不能帮自己点赞"}
    };

