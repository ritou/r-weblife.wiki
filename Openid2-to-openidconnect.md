Migration Guide from OpenID AuthN 2.0 to OpenID Connect
===

(I intend to send this suggestion to OpenID Connect Spec WG.)

This document assumes the situation that OP which has already supported OenID 2.0 begins to support OpenID Connect.  

> This document assumes the situation in which OP is an existing site which supports OpenID 2.0,
> and now is supporting the OpenID Connect.  
> OpenID 2.0 will be provided for the time being side by side.


* OP may stop OpenID 2.0 support sometime. Though it may be several years later.  
* OP may return different User Identifier for each protocols.  

This is suggestion of the procedures for RP to implement OpenID Connect without the re-registration of the user.

> Thuru the following procedures, RP can provide OpenID Connect without re-registering existing users.

* Both RP/OP do not have to update implementation of OpenID 2.0
* OP returns an identifier of OpenID 2.0 by OpenID Connect flow
* RP does not confuse a user as much as possible

> * Both RP and OP do not have to update implementation of OpenID 2.0
> * OP returns an ID Token including the existing OpenID 2.0  identifier in  OpenID Connect flow.
> * RP will make users confused as much as possible.

# OP

## Dynamic Client Registration

OP receives following parameters.

* require_openid2_claimed_id
 * OPTIONAL. (require openid2_claimed_id claim): Type: Logical - If the value is true, then the openid2_claimed_id claim in the id_token is REQUIRED. The returned Claim Value is the Claimed Identifier of OpenID 2.0. The openid2_claimed_id claim request in the request object overrides this setting.
* openid2_realm
 * OPTIONAL. This is "openid.realm" parameter which used at OpenID 2.0 Request for realm-based PPID generation.

TBD : 
* How to verify openid2_realm parameter?

## OpenID Request Object

If OP support the request with OpenID Request Object, RP is able to set claims to "id_token" member.

> "id_token":  
>  {  
>    "claims":  
>      {  
>       "auth_time": {"essential": true},  
>       ...  
>       "openid2_claimed_id": {"essential": true},  
>       "openid2_realm": "http://oid2rp.example.com/",  
>       "acr": { "values":["2"] }  
>      },  
>    "max_age": 86400  
>  }  

## ID Token

OP includes "openid2_claimed_id" to Payload.

> {  
>  "iss": "https://op.example.com",  
>  "user_id": "24400320",  
>  "aud": "s6BhdRkqt3",  
>  "nonce": "n-0S6_WzA2Mj",  
>  "exp": 1311281970,  
>  "iat": 1311280970,  
>  "openid2_claimed_id": "https://op.example.com/u/24400320",  
>  ...  
> }  

# RP

## User Interface

RP supports an identifier of OpenID Connect Discovery with an existing OpenID form.

The user may not notice that they can put Email into this form.  
RP may have to give a user some kind messages.  

##  Discovery

RP has to do discovery of OpenID Connect first.
When the identifier that a user input is not Connect's format, RP skip it.
If it failed, RP do discovery of OpenID 2.0.

* Email : Only Connect Discovery
* URL : Both Connect and 2.0 Discovery
* Domain : Both Connect and 2.0 Discovery
* XRI : Only OpenID 2.0 

## Request

If it works in OpenID Connect flow, RP requests "openid2_claimed_id" claim.

## Response Handling

RP checks whether "openid2_claimed_id" claim is included in ID Token.
If it is found, RP searches an existing user matching it.
