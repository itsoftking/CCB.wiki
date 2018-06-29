RequestContext context = SessionHolder.getSession().getRequestContext();
PageBody body = new PageBody();
PageBody newAccountPageBody = ServiceDispatcher.addItemInSessiion(""ACOUNT",body,context.SercieExecutionPlolicy.INTERNAL_SECURITY);