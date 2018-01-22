// -----------------------------------------------------------------------
// <copyright file="ODataRawQueryOptions.cs" company="Project Contributors">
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
namespace Net.Http.WebApi.OData.Query
{
    using System;
    using System.Net;
    using System.Web.Http;

    /// <summary>
    /// A class which contains the raw request values.
    /// </summary>
    public sealed class ODataRawQueryOptions
    {
        private readonly string rawQuery;

        /// <summary>
        /// Initialises a new instance of the <see cref="ODataRawQueryOptions"/> class.
        /// </summary>
        /// <param name="rawQuery">The raw query.</param>
        /// <exception cref="ArgumentNullException">Thrown if raw query is null.</exception>
        internal ODataRawQueryOptions(string rawQuery)
        {
            if (rawQuery == null)
            {
                throw new ArgumentNullException(nameof(rawQuery));
            }

            // Any + signs we want in the data should have been encoded as %2B,
            // so do the replace first otherwise we replace legitemate + signs!
            this.rawQuery = rawQuery.Replace('+', ' ');

            if (this.rawQuery.Length > 0)
            {
                // Drop the ?
                var query = this.rawQuery.Substring(1, this.rawQuery.Length - 1);

                var queryOptions = query.Split(SplitCharacter.Ampersand, StringSplitOptions.RemoveEmptyEntries);

                foreach (var queryOption in queryOptions)
                {
                    // Decode the chunks to prevent splitting the query on an '&' which is actually part of a string value
                    var rawQueryOption = Uri.UnescapeDataString(queryOption);

                    if (rawQueryOption.StartsWith("$select=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$select=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$select' cannot be empty.");
                        }

                        this.Select = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$filter=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$filter=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$filter' cannot be empty.");
                        }

                        this.Filter = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$orderby=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$orderby=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$orderby' cannot be empty.");
                        }

                        this.OrderBy = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$skip=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$skip=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$skip' cannot be empty.");
                        }

                        this.Skip = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$top=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$top=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$top' cannot be empty.");
                        }

                        this.Top = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$count=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$count=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$count' cannot be empty.");
                        }

                        this.Count = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$format=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$format=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$format' cannot be empty.");
                        }

                        this.Format = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$expand=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$expand=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$expand' cannot be empty.");
                        }

                        this.Expand = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$search=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$search=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$search' cannot be empty.");
                        }

                        this.Search = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$skiptoken=", StringComparison.Ordinal))
                    {
                        if (rawQueryOption.Equals("$skiptoken=", StringComparison.Ordinal))
                        {
                            throw new ODataException(HttpStatusCode.BadRequest, "The value for OData query '$skiptoken' cannot be empty.");
                        }

                        this.SkipToken = rawQueryOption;
                    }
                    else if (rawQueryOption.StartsWith("$", StringComparison.Ordinal))
                    {
                        throw new HttpResponseException(HttpStatusCode.BadRequest);
                    }
                }
            }
        }

        /// <summary>
        /// Gets the raw $count query value from the incoming request Uri if specified.
        /// </summary>
        public string Count
        {
            get;
        }

        /// <summary>
        /// Gets the raw $expand query value from the incoming request Uri if specified.
        /// </summary>
        public string Expand
        {
            get;
        }

        /// <summary>
        /// Gets the raw $filter query value from the incoming request Uri if specified.
        /// </summary>
        public string Filter
        {
            get;
        }

        /// <summary>
        /// Gets the raw $format query value from the incoming request Uri if specified.
        /// </summary>
        public string Format
        {
            get;
        }

        /// <summary>
        /// Gets the raw $orderby query value from the incoming request Uri if specified.
        /// </summary>
        public string OrderBy
        {
            get;
        }

        /// <summary>
        /// Gets the raw $search query value from the incoming request Uri if specified.
        /// </summary>
        public string Search
        {
            get;
        }

        /// <summary>
        /// Gets the raw $select query value from the incoming request Uri if specified.
        /// </summary>
        public string Select
        {
            get;
        }

        /// <summary>
        /// Gets the raw $skip query value from the incoming request Uri if specified.
        /// </summary>
        public string Skip
        {
            get;
        }

        /// <summary>
        /// Gets the raw $skip token query value from the incoming request Uri if specified.
        /// </summary>
        public string SkipToken
        {
            get;
        }

        /// <summary>
        /// Gets the raw $top query value from the incoming request Uri if specified.
        /// </summary>
        public string Top
        {
            get;
        }

        /// <summary>
        /// Returns a <see cref="string" /> that represents this instance.
        /// </summary>
        /// <returns>
        /// A <see cref="string" /> that represents this instance.
        /// </returns>
        public override string ToString() => this.rawQuery;
    }
}

========================

namespace Net.Http.WebApi.OData.Tests.Query
{
    using System;
    using System.Net;
    using System.Web.Http;
    using Net.Http.WebApi.OData.Query;
    using Xunit;

    public class ODataRawQueryOptionsTests
    {
        [Fact]
        public void Constructor_ThrowsArgumentNullException_ForNullHttpReuestMessage()
        {
            Assert.Throws<ArgumentNullException>(() => new ODataRawQueryOptions(null));
        }

        public class WhenCallingConstructorWithAllQueryOptions
        {
            private readonly ODataRawQueryOptions rawQueryOptions;

            public WhenCallingConstructorWithAllQueryOptions()
            {
                this.rawQueryOptions = new ODataRawQueryOptions(
                    "?$count=true&$expand=*&$filter=Name eq 'Fred'&$format=json&$orderby=Name&$search=blue OR green&$select=Name,Id&$skip=10&$skiptoken=5&$top=25");
            }

            [Fact]
            public void CountShouldBeSet()
            {
                Assert.Equal("$count=true", this.rawQueryOptions.Count);
            }

            [Fact]
            public void ExpandShouldBeSet()
            {
                Assert.Equal("$expand=*", this.rawQueryOptions.Expand);
            }

            [Fact]
            public void FilterShouldBeSet()
            {
                Assert.Equal("$filter=Name eq 'Fred'", this.rawQueryOptions.Filter);
            }

            [Fact]
            public void FormatShouldBeSet()
            {
                Assert.Equal("$format=json", this.rawQueryOptions.Format);
            }

            [Fact]
            public void OrderByShouldBeSet()
            {
                Assert.Equal("$orderby=Name", this.rawQueryOptions.OrderBy);
            }

            [Fact]
            public void SearchShouldBeSet()
            {
                Assert.Equal("$search=blue OR green", this.rawQueryOptions.Search);
            }

            [Fact]
            public void SelectShouldBeSet()
            {
                Assert.Equal("$select=Name,Id", this.rawQueryOptions.Select);
            }

            [Fact]
            public void SkipShouldBeSet()
            {
                Assert.Equal("$skip=10", this.rawQueryOptions.Skip);
            }

            [Fact]
            public void SkipTokenShouldBeSet()
            {
                Assert.Equal("$skiptoken=5", this.rawQueryOptions.SkipToken);
            }

            [Fact]
            public void TopShouldBeSet()
            {
                Assert.Equal("$top=25", this.rawQueryOptions.Top);
            }

            [Fact]
            public void ToStringShouldReturnTheOriginalQuery()
            {
                Assert.Equal(
                    "?$count=true&$expand=*&$filter=Name eq 'Fred'&$format=json&$orderby=Name&$search=blue OR green&$select=Name,Id&$skip=10&$skiptoken=5&$top=25",
                    rawQueryOptions.ToString());
            }
        }

        public class WhenCallingConstructorWithAnEmptyCount
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$count="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$count' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptyExpand
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$expand="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$expand' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptyFilter
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$filter="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$filter' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptyFormat
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$format="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$format' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptyOrderBy
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$orderby="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$orderby' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptySearch
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$search="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$search' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptySelect
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$select="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$select' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptySkip
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$skip="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$skip' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptySkipToken
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$skiptoken="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$skiptoken' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnEmptyTop
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<ODataException>(() => new ODataRawQueryOptions("?$top="));

                Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
                Assert.Equal("The value for OData query '$top' cannot be empty.", exception.Message);
            }
        }

        public class WhenCallingConstructorWithAnUnknownQueryOptionWhichDoesNotStartsWithADollar
        {
            [Fact]
            public void AnExceptionShouldNotBeThrown()
            {
                new ODataRawQueryOptions("wibble=*");
            }
        }

        public class WhenCallingConstructorWithAnUnknownQueryOptionWhichStartsWithADollar
        {
            [Fact]
            public void AnHttpResponseExceptionShouldBeThrown()
            {
                var exception = Assert.Throws<HttpResponseException>(() => new ODataRawQueryOptions("?$wibble=*"));

                Assert.Equal(HttpStatusCode.BadRequest, exception.Response.StatusCode);
            }
        }

        public class WhenCallingConstructorWithNoQueryOptions
        {
            private readonly ODataRawQueryOptions rawQueryOptions;

            public WhenCallingConstructorWithNoQueryOptions()
            {
                this.rawQueryOptions = new ODataRawQueryOptions(string.Empty);
            }

            [Fact]
            public void CountShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Count);
            }

            [Fact]
            public void ExpandShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Expand);
            }

            [Fact]
            public void FilterShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Filter);
            }

            [Fact]
            public void FormatShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Format);
            }

            [Fact]
            public void OrderByShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.OrderBy);
            }

            [Fact]
            public void SearchShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Search);
            }

            [Fact]
            public void SelectShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Select);
            }

            [Fact]
            public void SkipShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Skip);
            }

            [Fact]
            public void SkipTokenShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.SkipToken);
            }

            [Fact]
            public void TopShouldBeNull()
            {
                Assert.Null(this.rawQueryOptions.Top);
            }

            [Fact]
            public void ToStringShouldReturnEmpty()
            {
                Assert.Equal(string.Empty, rawQueryOptions.ToString());
            }
        }
    }
}