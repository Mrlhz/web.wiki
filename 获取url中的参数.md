# 获取url中的参数
```
function getQueryString(str) {
  if (typeof str !== 'string') {
    return {};
  }
  return decodeURI(str).split('&').map(param => {
    const tmp = param.split('=');
    const key = tmp[0];
    let value = tmp[1] || true;
    if (typeof value === 'string' && isNaN(Number(value)) === false) {
      value = Number(value); // if判断value == '123'时
    }
    return { key,value }; // {key: "enabled", value: true}
  }).reduce((params, item) => {
    const { key, value } = item;
    if (typeof params[key] === 'undefined') {
      params[key] = value;
    } else {
      params[key] = Array.isArray(params[key]) ? params[key] : [params[key]];
      params[key].push(value);
    }
    return params;
  }, {});
}

let url = 'http://www.domain.com/?user=anonymous&id=123&id=456&city=北京&enabled'

```

