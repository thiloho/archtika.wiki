## Introduction

The archtika CMS can be fully self-hosted and is a completely independent entity, meaning there are no external interfaces it needs to talk to. This gives you full control over your data.

Please note that after installation, the first user to be registered is the Administrator user, who will have access to the *Manage* tab, allowing them to manage all users registered on the system. You can see this tab in the [Preview section of the Content Management article](https://docs.archtika.com/articles/content-management#preview).

## NixOS

In nixpkgs there is a complete module for archtika which you can use to easily deploy it on your server and there are some settings you can play with.

Here is a sample setup with some of the [archtika module options](https://search.nixos.org/options?channel=unstable&size=50&sort=relevance&type=packages&query=services.archtika) provided, used in the deployment of the quality assurance instance:

```nix
# ...

let
  domain = "qs.archtika.com";
in
{
  # ...

  services.archtika = {
    enable = true;
    package = localArchtikaPackage;
    inherit domain;
    settings = {
      disableRegistration = true;
      maxWebsiteStorageSize = 50;
      maxUserWebsites = 2;
    };
  };

  security.acme = {
    acceptTerms = true;
    defaults.email = "thilo.hohlt@tutanota.com";
    certs."${domain}" = {
      inherit domain;
      extraDomainNames = [ "*.${domain}" ];
      dnsProvider = "porkbun";
      environmentFile = /var/lib/porkbun.env;
      group = "nginx";
    };
  };
}
```

For the `dnsProvider` and `dnsEnvironmentFile` options, you should read the [LEGO Documentation](https://go-acme.github.io/lego/dns/index.html), as this is the Let's Encrypt client and ACME library used by nixpkgs.

### Full-Text Search

The application uses PostgreSQL's full-text search capabilities to provide the ability to search for websites and articles.

For a better search experience, where Postgres also does stemming (reducing words to their root form) and stop word removal (filtering out common words like "up" and "that"), I recommend adjusting the `default_text_search_config`.

To do this for the archtika database only, you can use the following statement:

```sql
ALTER DATABASE your_database_name SET default_text_search_config = 'pg_catalog.english';
```

To do this for all your Postgres databases, you can add the following snippet to your NixOS configuration:

```nix
# ...

services.postgresql.settings.default_text_search_config = "pg_catalog.english";
```

## Docker

The ability to use Docker for installation may be available in the future, currently only NixOS modules are available as an option, as this project relies heavily on the Nix ecosystem for development environments, packaging and deployment.

## DNS Records

Going back to the example for the domain *qs.archtika.com*, these would be the required DNS records. Just change them to match your desired domain.

| TYPE | HOST | ANSWER | TTL | PRIORITY |
|------|------|--------|-----|----------|
| A | *.qs.archtika.com | 128.140.75.240 | 600 | |
| A | qs.archtika.com | 128.140.75.240 | 600 | |

## Custom domains

Currently, to create a custom domain for your website, you need to be the server administrator and adjust the NixOS configuration. This is because handling domain management at the application layer is a really complex topic and not yet feasible for archtika.

To see how this is done with two different domains, one a subdomain of the root domain being used and the other a completely different root domain, see https://github.com/archtika/archtika/blob/main/nix/deploy/prod/default.nix