// -----------------------------------------------------------------------
// <copyright file="ODataVersionHeaderValidationAttribute.cs" company="Project Contributors">
// Copyright 2012 - 2018 Project Contributors
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//    http://www.apache.org/licenses/LICENSE-2.0
//
// </copyright>
// -----------------------------------------------------------------------
namespace Net.Http.WebApi.OData
{
    using System;
    using System.Net;
    using System.Web.Http.Controllers;
    using System.Web.Http.Filters;

    /// <summary>
    /// An <see cref="ActionFilterAttribute"/> which validates the OData-Version header in a request.
    /// </summary>
    /// <seealso cref="System.Web.Http.Filters.ActionFilterAttribute" />
    [AttributeUsage(AttributeTargets.Class | AttributeTargets.Method, Inherited = true, AllowMultiple = false)]
    public sealed class ODataVersionHeaderValidationAttribute : ActionFilterAttribute
    {
        /// <summary>
        /// Occurs before the action method is invoked.
        /// </summary>
        /// <param name="actionContext">The action context.</param>
        public override void OnActionExecuting(HttpActionContext actionContext)
        {
            if (actionContext != null)
            {
                var headerValue = actionContext.Request.ReadHeaderValue(ODataHeaderNames.ODataVersion);

                if (headerValue != null && headerValue != ODataHeaderValues.ODataVersionString)
                {
                    actionContext.Response =
                        actionContext.Request.CreateODataErrorResponse(HttpStatusCode.NotAcceptable, Messages.UnsupportedODataVersion);
                }

                headerValue = actionContext.Request.ReadHeaderValue(ODataHeaderNames.ODataMaxVersion);

                if (headerValue != null && headerValue != ODataHeaderValues.ODataVersionString)
                {
                    actionContext.Response =
                        actionContext.Request.CreateODataErrorResponse(HttpStatusCode.NotAcceptable, Messages.UnsupportedODataVersion);
                }
            }

            base.OnActionExecuting(actionContext);
        }
    }
}

===

namespace Net.Http.WebApi.OData.Tests
{
    using System.Net;
    using System.Net.Http;
    using System.Web.Http;
    using System.Web.Http.Controllers;
    using System.Web.Http.Hosting;
    using System.Web.Http.Routing;
    using Moq;
    using Xunit;

    public class ODataVersionHeaderValidationAttributeTests
    {
        public class WhenCallingOnActionExecuting_WithODataMaxVersionHeaderContaining1_0
        {
            [Fact]
            public void AnHttpResponseExceptionIsThrown()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataMaxVersion, "1.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataMaxVersionHeaderContaining2_0
        {
            [Fact]
            public void AnHttpResponseExceptionIsThrown()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataMaxVersion, "2.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataMaxVersionHeaderContaining3_0
        {
            [Fact]
            public void AnHttpResponseExceptionIsThrown()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataMaxVersion, "3.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataMaxVersionHeaderContaining4_0
        {
            [Fact]
            public void TheResponseShouldNotBeSet()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataMaxVersion, "4.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Null(actionContext.Response);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataMaxVersionHeaderContaining5_0
        {
            [Fact]
            public void AnHttpResponseExceptionIsThrown()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataMaxVersion, "5.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataVersionHeaderContaining1_0
        {
            [Fact]
            public void TheResponseStatusCodeShouldBeSetToNotAcceptable()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataVersion, "1.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataVersionHeaderContaining2_0
        {
            [Fact]
            public void TheResponseStatusCodeShouldBeSetToNotAcceptable()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataVersion, "2.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataVersionHeaderContaining3_0
        {
            [Fact]
            public void TheResponseStatusCodeShouldBeSetToNotAcceptable()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataVersion, "3.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataVersionHeaderContaining4_0
        {
            [Fact]
            public void TheResponseShouldNotBeSet()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataVersion, "4.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Null(actionContext.Response);
            }
        }

        public class WhenCallingOnActionExecuting_WithODataVersionHeaderContaining5_0
        {
            [Fact]
            public void TheResponseStatusCodeShouldBeSetToNotAcceptable()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);
                httpRequestMessage.Headers.Add(ODataHeaderNames.ODataVersion, "5.0");

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Equal(HttpStatusCode.NotAcceptable, actionContext.Response.StatusCode);
                Assert.Equal("406", ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Code);
                Assert.Equal(Messages.UnsupportedODataVersion, ((ODataErrorContent)((ObjectContent<ODataErrorContent>)actionContext.Response.Content).Value).Error.Message);
            }
        }

        public class WhenCallingOnActionExecuting_WithoutODataVersionHeaders
        {
            [Fact]
            public void TheResponseShouldNotBeSet()
            {
                TestHelper.EnsureEDM();

                var httpConfiguration = new HttpConfiguration();

                var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Products");
                httpRequestMessage.Properties.Add(HttpPropertyKeys.HttpConfigurationKey, httpConfiguration);

                var controllerContext = new HttpControllerContext(httpConfiguration, new Mock<IHttpRouteData>().Object, httpRequestMessage);

                var actionContext = new HttpActionContext(controllerContext, new Mock<HttpActionDescriptor>().Object);

                var attribute = new ODataVersionHeaderValidationAttribute();
                attribute.OnActionExecuting(actionContext);

                Assert.Null(actionContext.Response);
            }
        }
    }
}