* References
  * == **Websites** 
  * [PHP Security Manual](http://www.php.net/manual/en/security.php) (php.net)
  * [PHP Security Cheat Sheet](https://www.owasp.org/index.php/PHP_Security_Cheat_Sheet) (owasp.org)
  * [PHP Security Leading Practice](https://www.owasp.org/index.php/Leading_PHP_Security_Practice)
  * [PHP Security Guide](http://phpsec.org/projects/guide/) (phpsec.org)
  * [Top 10 PHP Security Vulnerabilities](http://phpmaster.com/top-10-php-security-vulnerabilities/) (phpmaster.com)
  * [25 PHP Security Best Practices For Sys Admins](http://www.cyberciti.biz/tips/php-security-best-practices-tutorial.html) (cyberciti.biz)
  * == **Books and docs**
  * [Essential PHP Security](http://phpsecurity.org/) (Chris Shiflett)
  * [Pro PHP Security](http://it-ebooks.info/book/2055/) (Chris Synder, Thomas Myer and Michael Southwell)
  * [PHP Application Security Checklist](http://www.sk89q.com/2009/08/definitive-php-security-checklist/) (sk89q.com)
 
**TODO**
* Deployment
  * apache
  * nginx
  * PHP
  * MySQL
  * Pi
* Pi development
  * Input filtering
    * Read parameters from input: see `Pi\Utility\Filter`; `Pi\Mvc\Controller\Plugin\Params`
      * GET: `$var = _get('var_name', 'int');` alias in a controller action: `$var = $this->params()->get('var_name', 'int');`
      * POST: `$var = _post('var_name', 'int');` alias in a controller action: `$var = $this->params()->post('var_name', 'int');`
      * PUT: `$var = _put('var_name', 'int');` alias in a controller action: `$var = $this->params()->put('var_name', 'int');`
      * Generic: `$var = _request('var_name', 'int');` alias in a controller action: `$var = $this->params()->request('var_name', 'int');`
  * Filter a value: `$var = _filter($rawValue, 'email');`
  * Sanitize a value: `$value = _sanitize($rawValue, 'float', 'allow_thousand');`
  * Escape a string: `$escapedText = _escape($rawText[, ''|'html'|'css'|'url']);
  * Strip a string: `$strippedText = _strip($rawText[, ' '|'-']);
* Auditing and monitoring 